# IR, Error Handling, and `MIRBuilder`

Headers:
- `<mirnext/Support/Result.hpp>`
- `<mirnext/IR/IR.hpp>`
- `<mirnext/IR/Builder.hpp>`

MIRNext uses an explicit ownership model without C++ exceptions or RTTI. One `ir::Program` owns all modules, symbols, functions, basic blocks, registers, and instructions; builders and references borrow from that storage.

---

## 1. Error Handling: `Result<T>` and `OptionalRef<T>`

Because MIRNext compiles with `-fno-exceptions`, fallible operations return `mirnext::Result<T>` (marked `[[nodiscard]]`):

- **`Result<T>`** — owns a value `T` on success or an `Error` (`{ErrorCode code, std::string message}`) on failure.
- **`Result<T&>`** — borrows a non-null lvalue reference `T&` on success or carries an `Error`.
- **`Result<void>`** — reports success or carries an `Error`.

### Checking and Accessing Results

```cpp
auto session = mirnext::execution::ExecutionSession::create(std::move(program));
if (!session) {
  std::cerr << session.error().message << '\n';
  return 1;
}

// Pointer-like ergonomic access (*result and result->member()):
auto answer = session->call_i64("math", "square", {7});
if (!answer) {
  std::cerr << answer.error().message << '\n';
  return 1;
}
std::int64_t value = *answer;
```

> **Note:** Calling `*result`, `result->...`, `result.value()`, or `result.error()` on the wrong state terminates via `std::abort()`. Always check `if (result)` or `result.has_value()` first.

### Propagation Macros

`<mirnext/Support/Result.hpp>` provides three helper macros for functions returning `Result<...>`:

- `MIRNEXT_RESULT_RET(expr)` — evaluates `expr` once; if it fails, returns `Error` from the current function.
- `MIRNEXT_TRY_VALUE(name, expr)` — evaluates `expr`; returns on error, or moves the unwrapped value into a new local `name` in the current scope.
- `MIRNEXT_RESULT_FAULT(expr)` — prints `file:line: message` to `std::cerr` and calls `std::exit(EXIT_FAILURE)` on failure (intended for tests, tools, and examples).

```cpp
mirnext::Result<std::int64_t> run_once(mirnext::ir::Program program) {
  MIRNEXT_TRY_VALUE(session, mirnext::execution::ExecutionSession::create(std::move(program)));
  MIRNEXT_TRY_VALUE(fn, session.find_function("demo", "entry"));
  return fn.call_i64({21});
}
```

### Nullable Borrowed Views (`OptionalRef<T>`)

Lookup queries that can legitimately miss without producing a diagnostic (such as `program.find_module("m")` or `module.find_symbol("s")`) return `OptionalRef<T>`:

- `opt.has_value()` checks presence (`opt.get()` returns `T*` or `nullptr`).
- `opt.value()` returns `T&` (aborts if empty).
- `OptionalRef<T>` never owns or extends the lifetime of the underlying IR node.

---

## 2. IR Ownership and Lifetimes

- **`ir::Program`** is move-only and owns all IR arenas. Moving a `Program` preserves the memory addresses and identities of every `Module`, `Symbol`, `Function`, `BasicBlock`, `Register`, and `Instruction` inside it.
- **`MIRBuilder`** borrows a `Program&` (or an existing `Function&` / `BasicBlock&`) for a single construction or editing batch.
- **`Value`**, **`CallResult`**, and node pointers (`Module*`, `Function*`, `BasicBlock*`, `const Symbol*`, `const GlobalVariable*`, `const GlobalData*`) borrow the `Program`, not the `MIRBuilder`.
- **`MIRBuilder` Error Latching:** Instead of forcing error checks after every instruction, `MIRBuilder` records the **first** error internally and turns subsequent builder calls into safe no-ops. Call `builder.finish()` when done—it validates the modified IR, closes the batch, and returns `Result<void>`. Do not execute or serialize a `Program` before calling `finish()`.

---

## 3. Types and Signatures

### Scalar, Pointer, Block, and Vector Types

`ir::Type` (`<mirnext/IR/IR.hpp>`) represents MIR value types:

| Category | Construction | Notes |
| --- | --- | --- |
| Integers | `Type(Type::Kind::I8)` .. `I64`, `U8` .. `U64`, `Type::i64()`, `Type(Type::Kind::Bool)` | Signed/unsigned 8, 16, 32, 64-bit and `bool` |
| Floating-point | `Type(Type::Kind::F32)`, `Type(Type::Kind::F64)`, `Type(Type::Kind::LongDouble)` | IEEE-754 `f32`/`f64` and target `ld` |
| Pointer | `Type::pointer()` | 64-bit native address (`p`) |
| Aggregate ABI blocks | `Type::block(size, BlockClass)`, `Type::return_block(size)` | By-value aggregate arguments and sret buffers |
| 128-bit SIMD | `Type::vector128(Type::VectorElement::I32, 4)` | `i8x16`/`u8x16`, `i16x8`/`u16x8`, `i32x4`/`u32x4`, `i64x2`/`u64x2`, `f32x4`, `f64x2` |

### Function Signatures

For ordinary C++ scalar/pointer signatures with zero or one return value, pass a C++ function type directly to templated builder methods:

```cpp
builder.create_function<std::int64_t(const float*, std::uint32_t)>(module, "scan");
auto* host_fn = builder.create_import<double(double, double)>(module, "hypot");
```

For multiple return values, variadic functions, vector parameters/results, or aggregate `blk` parameters, construct `ir::Signature` explicitly:

```cpp
Signature sig{
    .results = {Type::i64(), Type(Type::Kind::F64)},
    .parameters = {Type::block(16), Type(Type::Kind::F64)},
    .variadic = false,
};
builder.create_function(module, "unpack_and_sum", sig);
```

---

## 4. Building Functions and Control Flow

Creating a function automatically creates its entry `BasicBlock` and sets the builder's insertion point to it.

```cpp
#include <mirnext/IR/Builder.hpp>

mirnext::Result<mirnext::ir::Program> build_abs_diff() {
  using namespace mirnext;
  using namespace mirnext::ir;

  Program program;
  MIRBuilder b(program);
  auto* mod = b.create_module("math");
  b.create_function<std::int64_t(std::int64_t, std::int64_t)>(mod, "abs_diff");

  auto lhs = b.argument(0);
  auto rhs = b.argument(1);
  auto* ge_block = b.create_block("lhs_ge_rhs");
  auto* lt_block = b.create_block("lhs_lt_rhs");

  b.create_compare_branch(Comparison::GreaterEqual, lhs, rhs, ge_block);
  b.create_jump(lt_block);

  b.set_insert_point(ge_block);
  b.create_return(b.create_sub(lhs, rhs));

  b.set_insert_point(lt_block);
  b.create_return(b.create_sub(rhs, lhs));

  MIRNEXT_RESULT_RET(b.finish());
  return program;
}
```

### Key Arithmetic, Conversion, and Branch Methods

- **Values & Registers:** `argument(index)`, `constant(scalar)`, `constant_i64(v)`, `create_register(type, name, hardware)`, `create_assign(dst, src)`
- **Arithmetic & Bitwise:** `create_add`, `create_sub`, `create_mul`, `create_div`, `create_mod`, `create_neg`, `create_and`, `create_or`, `create_xor`, `create_bit_not`, `create_shl`, `create_shr`
- **Comparisons & Logic:** `create_eq`, `create_ne`, `create_lt`, `create_le`, `create_gt`, `create_ge`, `create_logical_not`
- **Type Conversions:** `create_convert(value, destination_type)`, `create_bitcast(value, destination_type)`
- **Control Flow:** `create_block(name)`, `set_insert_point(block)`, `create_jump(block_or_label)`, `create_cond_branch(cond, target, when_true)`, `create_compare_branch(cmp, lhs, rhs, target)`, `create_switch(index, targets)`, `create_return(...)`

---

## 5. Memory, Module Data, and Stack Scopes

### Addressing Memory

`b.memory(type, base, displacement, index, scale)` constructs a typed memory operand `base + index * scale + displacement`:

```cpp
// Load element i from an int32_t* array in argument(0):
auto addr = b.argument(0);
auto idx = b.argument(1);
auto elem = b.create_load(b.memory(Type(Type::Kind::I32), addr, /*displacement=*/0, idx, /*scale=*/4));
b.create_store(b.memory(Type(Type::Kind::I32), addr, 0, idx, 4), elem);
```

> **Important (Hardware-Bound Registers):** Registers created with a physical hardware binding (`create_register(type, "r", "rax")`) have no memory address. Copy their value into an ordinary virtual register before calling `create_address_of`; writes through that pointer update the local copy.

### Module Variables, Constants, and Cross-Module Symbols

- **Typed Module Variables:**
  - `create_variable(mod, "counter", std::int64_t{0}, /*writable=*/true)`
  - `create_import_variable(mod, "counter", Type::i64(), /*writable=*/true)`
  - Load/store directly via `b.create_load(var)` and `b.create_store(var, value)`.
- **Raw Data Sections (`GlobalData`):**
  - `create_data(mod, name, InitializedData{...}, writable)` or `ZeroData{size}`, `SymbolReference`, `LabelReference`, `ExpressionData`.
- **Cross-Module Exports and Imports:**
  - Mark definitions visible across modules in the same `Program` with `b.export_symbol(fn_or_var_or_data)`.
  - Reference symbols from another module or the host via `b.create_import<Sig>(mod, name)` or `b.create_import_variable(...)`.
  - See [examples/native-cross-module.cpp](../examples/native-cross-module.cpp) and [examples/native-variables.cpp](../examples/native-variables.cpp).

### Dynamic Stack Allocation and Scopes

- `create_stack_alloc(size_value)` allocates dynamic stack memory (`alloca`).
- `begin_stack_scope(name)` / `end_stack_scope(scope)` bracket scoped stack allocations so jumps out of a scope automatically restore the stack pointer during materialization (`ir::materialize` runs automatically during optimization and session loading). See [examples/native-stack-scope.cpp](../examples/native-stack-scope.cpp).

---

## 6. Calls, Block Arguments, Multiple Results, and Variadics

- **Direct & Inline Calls:** `auto call = b.create_call(callee, {arg0, arg1});` (`create_inline_call` hints inlining).
  - Single result: `call.value()`
  - Multiple results: `call.result(0)`, `call.result(1)`, `call.result_count()`
- **Indirect Calls:** `auto proto = b.create_prototype(mod, "proto", sig); b.create_indirect_call(proto, fn_ptr, {arg0});`
- **Aggregate By-Value & Return Buffers:**
  - Pass a struct by value: `b.block_argument(ptr_value, Type::block(size, cls))`
  - Pass an aggregate return buffer: `b.return_buffer(ptr_value, size)`
  - See [examples/native-calls.cpp](../examples/native-calls.cpp) and [examples/execution-values.cpp](../examples/execution-values.cpp).
- **Variadic Functions:** Set `Signature::variadic = true` and use `create_va_start`, `create_va_arg`, `create_va_address`, `create_va_block`, and `create_va_end`.

---

## 7. Cloning, Verification, Diagnostics, and Editing

- **`ir::clone(program)` / `ir::clone(module)`** creates a deep, independently owned `Result<Program>`.
- **`program.verify()` / `module.verify()` / `function.verify()`** checks structural and type invariants.
- **`ir::dump(program)` / `ir::dump(function)`** formats human-readable diagnostic IR (distinct from portable MIR text serialization; see [serialization.md](serialization.md)).
- **In-Place Mutation:** Open a `MIRBuilder` on an existing `Function&` or `BasicBlock&` to use `replace_instruction`, `replace_operand`, `insert_before`, `move_before`, `erase_instruction`, `replace_uses`, `split_before`, `merge_fallthrough`, and `erase_blocks`, then call `finish()`.

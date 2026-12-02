# Execution, Host Bindings, and Code Memory

Headers:
- `<mirnext/Execution/Session.hpp>`
- `<mirnext/Execution/Options.hpp>`
- `<mirnext/Execution/Function.hpp>`
- `<mirnext/Execution/Data.hpp>`
- `<mirnext/Execution/Value.hpp>`
- `<mirnext/Execution/Entry.hpp>`
- `<mirnext/Execution/Invocation.hpp>`
- `<mirnext/Execution/CodeMemory.hpp>`

`execution::ExecutionSession` links modules, resolves host imports, initializes module data and expression globals, optimizes IR when needed, and exposes one typed call interface across interpretation and native JIT modes.

---

## 1. Creating a Session and Handle Lifetimes

`ExecutionSession::create` accepts a `Program` (borrowed or moved), a single `Module`, or a pre-optimized `transforms::OptimizedProgram`:

```cpp
auto session = mirnext::execution::ExecutionSession::create(std::move(program), options);
if (!session) {
  std::cerr << session.error().message << '\n';
  return 1;
}
```

### Independent Handle Ownership

`FunctionHandle`, `DataHandle`, and `NativeEntry` share ownership of the underlying loaded program image:
- You can extract a `FunctionHandle` via `session->find_function("module", "name")` and let both the source `ir::Program` and `ExecutionSession` go out of scope; the handle remains valid and callable.
- Foreign handles from one session are rejected if passed to another session (`session->owns(handle)` checks membership).
- **Thread Safety:** Independent sessions and independent `CodeMemoryProvider` allocations can be used concurrently. Calls and global variable mutations against the *same* loaded program require external synchronization.

---

## 2. Execution Modes and Engine Selection

Configure how definitions execute via `ExecutionOptions`:

| Policy | Configuration | Behavior |
| --- | --- | --- |
| **Eager JIT** (default) | `.mode = ExecutionMode::JIT`, `.link = {.compilation = JITCompilation::Eager}` | Optimizes at O2 (unless overridden) and compiles all functions up front into immutable executable pages |
| **Lazy JIT** | `.mode = ExecutionMode::JIT`, `.link = {.compilation = JITCompilation::Lazy}` | Publishes stable native entry stubs; compiles each function on first call while preserving integer/FP/vector registers |
| **Basic-Block Versioning (BBV)** | `.mode = ExecutionMode::JIT`, `.link = {.compilation = JITCompilation::BlockVersioning}` | Prepares machine IR at load time and specializes/compiles individual basic-block versions on demand into a bounded `CodeArena` |
| **Interpreter** | `.mode = ExecutionMode::Interpreter` | Executes materialized register IR directly without native compilation; supports instruction and call-depth budgets |
| **Per-Function Mixed** | `.select_engine = [](const ir::Function&) -> Result<ExecutionEngine> { ... }` | Chooses `Interpreter`, `EagerJIT`, `LazyJIT`, or `BlockVersioning` per function inside one shared symbol and global-data image (`session->mode()` reports `ExecutionMode::Mixed`) |

### Mixed-Engine Example

```cpp
using namespace mirnext::execution;

auto session = ExecutionSession::create(
    std::move(program),
    {.select_engine = [](const mirnext::ir::Function& fn) -> mirnext::Result<ExecutionEngine> {
      if (fn.symbol().name() == "cold_init")
        return ExecutionEngine::Interpreter;
      return ExecutionEngine::LazyJIT;
    }});
```

When native and interpreted functions coexist, MIRNext automatically publishes native ABI thunks for interpreted definitions so indirect calls and function pointers work seamlessly across engines. See [examples/mixed-engines.cpp](../examples/mixed-engines.cpp) and [examples/bbv-session.cpp](../examples/bbv-session.cpp).

---

## 3. Calling Functions and Passing Values

### Fast Scalar Calls

For functions taking homogeneous scalar arguments and returning a single matching result:

```cpp
// Direct lookup + call:
auto r1 = session->call_i64("math", "add", {20, 22});

// Repeated calls through a cached handle:
MIRNEXT_TRY_VALUE(fn, session->find_function("math", "add"));
auto r2 = fn.call_i64({100, 200});
auto r3 = fn.call_u64({1ULL, 2ULL});
auto r4 = fn.call_double({1.5, 2.5});
```

`call_i64` and `call_u64` also accept narrow integer parameters (`i8`–`i32`, `u8`–`u32`, `bool`) and pointer bit patterns (`Type::pointer()`).

### General Calls: Mixed Types, Vectors, Aggregates, and Multiple Results

Use `call(...)` with `ExecutionArgument` and `ScalarValue` (`<mirnext/Execution/Value.hpp>`):

```cpp
std::array<std::int64_t, 2> pair{20, 22};
std::array args{
    ExecutionArgument::block(std::as_bytes(std::span(pair))),
    ExecutionArgument(2.5),
};

MIRNEXT_TRY_VALUE(results, fn.call(args));
MIRNEXT_TRY_VALUE(sum, results[0].as_i64());
MIRNEXT_TRY_VALUE(scale, results[1].as_double());
```

- **128-bit Vectors:** Construct arguments with `ScalarValue::vector(vec_type, byte_span)` and read results with `result.as_vector()` (16-byte span).
- **Aggregate Return Buffers (`rblk`):** Pass writable storage with `ExecutionArgument::return_buffer(writable_byte_span)`.
- **Platform Note:** System V x86_64 and Linux/macOS AArch64 support multiple return values in both JIT and interpreter modes. Windows x86_64 JIT supports a single return value per function (multiple return values remain supported in the interpreter; see [examples/execution-values.cpp](../examples/execution-values.cpp)).

### Inspecting and Mutating Module Globals (`DataHandle`)

```cpp
MIRNEXT_TRY_VALUE(data, session->find_data("counter", "total"));
std::span<const std::byte> ro = data.bytes();
MIRNEXT_TRY_VALUE(rw, data.writable_bytes()); // Fails if variable/data was marked read-only
```

---

## 4. Binding Host C/C++ Functions and Data

Unresolved MIR imports are bound at session creation through `ExecutionOptions::link.resolve`, which receives `const ImportRequest&` (`request.module`, `request.name`, `request.signature()`, `request.variable()`) once per distinct unresolved symbol.

> **Lifetime Rule:** Host functions and external data buffers returned in `ExternalSymbol` must outlive the `ExecutionSession` and all `FunctionHandle` / `DataHandle` / `NativeEntry` objects derived from it. Definitions inside the `Program` take precedence over `resolve`.

### A. Binding a Native C/C++ Function (JIT and Interpreter)

Provide the raw function address and exact `ir::Signature`:

```cpp
double host_fma(double a, double b, double c) { return a * b + c; }

ExecutionOptions opts{
    .link = {
        .resolve = [](const ImportRequest& req) -> Result<ExternalSymbol> {
          if (req.name == "host_fma") {
            return ExternalSymbol{
                .address = reinterpret_cast<std::uintptr_t>(&host_fma),
                .signature = ir::signature<double(double, double, double)>(),
            };
          }
          return Error{ErrorCode::UnknownName, "unresolved import: " + std::string(req.name)};
        },
    },
};
```

When `ExecutionOptions::native_calls` is `true` (the default), the interpreter can also invoke native ABI addresses directly.

### B. Binding a Pure C++ Callback (`InterpreterHostFunction`)

For sandboxed interpretation (or mixed sessions) where you want to handle calls via `std::span<const ExecutionArgument>` without exposing a raw C ABI function:

```cpp
ExternalSymbol sym{
    .address = 0,
    .signature = ir::signature<std::int64_t(std::int64_t)>(),
};
sym.interpret = [](std::span<const ExecutionArgument> args) -> Result<std::vector<ScalarValue>> {
  MIRNEXT_TRY_VALUE(x, args[0].scalar().value().as_i64());
  return std::vector<ScalarValue>{ScalarValue(x * 2)};
};
```

See [examples/native-interpreter.cpp](../examples/native-interpreter.cpp).

### C. Passing MIR Function Pointers Back to C++ Host Code

1. **Calling MIR through a raw C++ function pointer:** Obtain a `NativeEntry` via `fn.native_entry()` (or `session->native_entry(fn)`). `NativeEntry` keeps the executable memory and program image alive. Wrap raw C pointer invocations in an `ExecutionInvocation` scope (`<mirnext/Execution/Invocation.hpp>`) if runtime traps/diagnostics can occur across the boundary (checked `session->call*` methods manage `ExecutionInvocation` automatically).
2. **Host C++ calling back into pure-interpreter functions:** Set `.native_entries = true` in `ExecutionOptions` so interpreted functions receive native ABI entry stubs that re-enter the interpreter within the active invocation's instruction and call-depth budgets. See [examples/interpreted-callback.cpp](../examples/interpreted-callback.cpp).

### D. Binding Host Global Variables / Data (`ExternalData`)

```cpp
alignas(8) static std::int64_t shared_counter = 100;

ExternalSymbol data_sym{
    .address = reinterpret_cast<std::uintptr_t>(&shared_counter),
    .data = ExternalData{
        .size = sizeof(shared_counter),
        .writable = true,
        .scalar_type = ir::Type::i64(),
    },
};
```

---

## 5. Interpreter Budgets, BBV Arenas, and Custom Code Memory

- **Interpreter Limits:** Set `ExecutionOptions::instruction_limit` and `ExecutionOptions::call_depth_limit` (non-zero) to bound untrusted or runaway interpreted executions cleanly with an `Error`.
- **BBV Controls:** Configure `ExecutionOptions::link.block_versioning` (`code_capacity` in bytes, defaulting to 1 MiB per function, plus an optional `BlockCompilationSnapshot` observer). Inspect per-function metrics via `fn.block_statistics()`.
- **Custom Executable Memory (`CodeMemoryProvider`):** Implement `CodeMemoryProvider` (`page_size`, `allocate`, `release`, `make_writable`, `make_executable`, `flush`) and pass it to `ExecutionOptions::link.memory_provider` (or standalone `CodeMemory` / `CodeArena`) to control W^X page mapping, custom arenas, or memory accounting. Published batches never reopen or mutate previously executable pages. See [examples/custom-code-memory.cpp](../examples/custom-code-memory.cpp).

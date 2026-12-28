# Architecture and Machine Pipeline

MIRNext is structured as a single C++20 library target (`MIRNext::MIRNext`) with strict boundary invariants between public headers (`include/mirnext/`) and private implementation details (`lib/`).

---

## 1. Subsystem Overview

```mermaid
flowchart LR
  Builder["MIRBuilder / Serialization"] --> IR["ir::Program"]
  IR --> Analysis["Analysis (CFG, Loops, Dominance)"]
  IR --> Transforms["Transforms (O0-O3, SSA, SLP)"]
  Transforms --> OptIR["OptimizedProgram"]
  OptIR --> Session["ExecutionSession"]
  IR --> Session
  Session --> Interp["Interpreter"]
  Session --> CodeGen["CodeGen & TargetMachine"]
  CodeGen --> CodeMem["CodeMemory / CodeArena"]
```

| Layer | Public Header Directory | Responsibility |
| --- | --- | --- |
| **Support** | `include/mirnext/Support` | `Result<T>`, `OptionalRef<T>`, `Error`, and `SparseBitSet` |
| **IR** | `include/mirnext/IR` | `Program`, `Module`, `Function`, `BasicBlock`, `Instruction`, `Type`, `MIRBuilder`, `SSARewriter`, cloning, verification, and stack-scope materialization |
| **Serialization** | `include/mirnext/Serialization` | Portable `.mir` text parser/writer and `.bmir` compressed/raw binary codec |
| **Analysis** | `include/mirnext/Analysis` | CFG, traversal orders, dominance, loop trees, and `ModuleAnalysisManager` / `FunctionAnalysisManager` with revision-based invalidation |
| **Transforms** | `include/mirnext/Transforms` | `FunctionPassManager`, `ModulePassManager`, `O0`–`O3` optimization pipeline, internal SSA passes, `SLPVectorize`, and `VectorCombine` |
| **Target** | `include/mirnext/Target` | `TargetMachine`, physical register banks, calling conventions (`ABI`), addressing legality, and `VectorCostModel` |
| **CodeGen** | `include/mirnext/CodeGen` | Owning `MachineFunction`, lowering, operand legalization, coalescing, register allocation, spill/edge rewriting, frame layout, machine encoding, and BBV specialization |
| **Execution** | `include/mirnext/Execution` | `ExecutionSession`, linker, global data placement, interpreter, eager/lazy/BBV JIT runtime, host ABI thunks, and W^X `CodeMemoryProvider` |

---

## 2. Public API and Header Invariants

`tests/Architecture.py` enforces strict structural rules across the repository during CTest:

1. **C++20 Extensions Only:** Source and header files use `.cpp`, `.hpp`, and `.def` exclusively (no legacy `.c` or `.h` files).
2. **Self-Contained Public Headers:** Installed headers under `include/mirnext/` never include private headers under `lib/internal/`.
3. **Value & Reference Ownership:**
   - Public owning factories return value objects (`Result<Program>`, `Result<ExecutionSession>`, `Result<CompiledFunction>`), never `Result<std::unique_ptr<T>>`.
   - Public fallible lookups return `Result<T&>`, never `Result<T*>`.
   - Nullable non-error lookups return `OptionalRef<T>`.
4. **No Exceptions / No RTTI:** Core library, tools, examples, and tests compile with `-fno-exceptions -fno-rtti` on GCC/Clang and `/EHs-c- /GR-` (`_HAS_EXCEPTIONS=0`) on MSVC.

---

## 3. Supported Targets and ABIs

`target::TargetMachine::native()` inspects and validates the current host platform (cross-target execution is intentionally rejected so target facts cannot accidentally mismatch host execution):

| Architecture | Operating System | `target::ABI` | Vector ISA |
| --- | --- | --- | --- |
| `x86_64` | Linux, macOS | `ABI::X86SysV` | SSE2 |
| `x86_64` | Windows | `ABI::X86Windows` | SSE2 |
| `AArch64` | Linux | `ABI::AArch64Linux` | NEON |
| `AArch64` | macOS | `ABI::AArch64MacOS` | NEON |

---

## 4. Machine Compilation Pipeline (`CodeGen`)

While most embedders compile through `ExecutionSession`, `codegen::MachineCompilation` (`<mirnext/CodeGen/Compilation.hpp>`) exposes standalone whole-function and incremental compilation without retaining source IR:

1. `PrepareMachineIR` — translates verified, materialized register IR into `MachineFunction` (optional `MachineEditor` mutations are permitted before lowering).
2. `Machinize` — target ABI argument/return lowering and instruction selection (`X86Lowering` / `AArch64Lowering`).
3. `LegalizeOperands` — enforces target two-address, immediate, and register-bank constraints.
4. `Coalesce` → `Liveness` → `LiveRanges` → `Allocate` — copy coalescing, dataflow liveness, live-range construction, and physical register assignment.
5. `Rewrite` → `EdgeSpills` → `StripProperties` — virtual-to-physical register rewriting, spill/reload emission, and CFG edge split handling.
6. `PostLiveness` → `Combine` → `DeadCode` — post-allocation instruction combining and dead-instruction cleanup.
7. `Frame` — stack frame layout (callee-saved GP/vector registers, red-zone control, variadic save areas, and dynamic stack alignment).
8. `Encode` — native machine-code emission, branch relaxation, switch jump tables, constant pools, and symbol relocations into an owning `CompiledFunction`.

```cpp
MIRNEXT_TRY_VALUE(target, mirnext::target::TargetMachine::native());
MIRNEXT_TRY_VALUE(compiled, mirnext::codegen::compile_function(fn, target, {
    .optimization_level = 2,
    .preserve_host_registers = true,
}));
MIRNEXT_TRY_VALUE(executable, mirnext::execution::CodeMemory().publish(std::move(compiled)));
```

See [examples/native-machine-ir.cpp](../examples/native-machine-ir.cpp) for step-by-step stage inspection and [examples/native-compile.cpp](../examples/native-compile.cpp) for standalone code publication.

---

## 5. Lazy JIT and Basic-Block Versioning (BBV)

- **Lazy JIT (`JITCompilation::Lazy`):** Functions receive immutable native entry gates at load time. On first call, a shared resolver preserves argument registers (integer, XMM/NEON, and x87 where applicable), compiles and publishes the whole function into a new immutable batch, and atomically updates dispatch without modifying previously executable code pages.
- **Basic-Block Versioning (`JITCompilation::BlockVersioning`):** `prepare_machine_function(..., MachinePreparationKind::BlockVersioning)` runs up through `Frame` while retaining value/type property operations. At runtime, reached basic blocks are specialized and encoded on demand into a per-function `CodeArena` (`BlockCompilationOptions::code_capacity`), patching warm block-to-block edges while keeping cold gates retryable on diagnostic failures. See [examples/native-bbv.cpp](../examples/native-bbv.cpp) and [examples/bbv-session.cpp](../examples/bbv-session.cpp).

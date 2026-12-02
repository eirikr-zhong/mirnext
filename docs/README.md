# MIRNext Documentation

MIRNext is an embeddable C++20 register IR, optimizer, interpreter, and lightweight native JIT for **x86_64** (Linux, macOS, Windows) and **AArch64** (Linux, macOS). All libraries and tools build cleanly with `-fno-exceptions` and `-fno-rtti`.

## Guides

| Guide | Audience | Topics Covered |
| --- | --- | --- |
| [IR, Error Handling, and `MIRBuilder`](ir-and-builder.md) | Embedders | `Result<T>` & `OptionalRef<T>`, `Program` ownership, `MIRBuilder` batches, types, control flow, memory, calls, stack scopes, and IR editing |
| [Execution, Host Bindings, and Code Memory](execution-and-linking.md) | Embedders | `ExecutionSession`, `Interpreter` / `Eager` / `Lazy` / `BlockVersioning` / mixed engines, `FunctionHandle` & `DataHandle`, C/C++ host imports, callbacks, and `CodeMemoryProvider` |
| [Text and Binary Serialization](serialization.md) | Embedders | Portable `.mir` text and `.bmir` binary formats, resource limits, diagnostics vs `ir::dump`, and C++ byte-array embedding |
| [Optimization, Custom Passes, and SIMD128](optimization-and-simd.md) | Embedders & Compiler Authors | `O0`–`O3` pipeline, `PassManager` & `AnalysisManager`, WebAssembly Core 2.0 `SIMD128` operations, and opt-in `SLPVectorize` |
| [Architecture and Machine Pipeline](architecture.md) | Contributors & Advanced Users | Subsystem boundaries, ownership invariants, target ABIs, `MachineCompilation` stages, and BBV internals |

## Tools and Benchmarks

- [Command-Line Utilities (`m2b`, `b2m`, `b2cpp`, `mir-bin-run`, `mir-embedded-run`)](../tools/README.md)
- [Microbenchmarks and Reference Suites](../benchmarks/README.md)
- [Runnable API Examples](../examples)

# MIRNext

MIRNext is an embeddable register IR, optimizer, interpreter, and lightweight native JIT written in C++20. Build typed IR with an explicit `MIRBuilder`, optimize it, and execute it through one `ExecutionSession`. SSA is internal to the optimizer.

- **Native targets:** `x86_64` on Linux, macOS, and Windows; `AArch64` on Linux and macOS.
- **Zero C++ runtime overhead:** builds cleanly without exceptions (`-fno-exceptions`) or RTTI (`-fno-rtti`), using `Result<T>` across all stage and execution boundaries.

## Quick start

```cpp
#include <mirnext/Execution/Session.hpp>
#include <iostream>

int main() {
  using namespace mirnext;
  using namespace mirnext::ir;

  Program program;
  MIRBuilder builder(program);
  auto* module = builder.create_module("example");
  builder.create_function<std::int64_t(std::int64_t)>(module, "add_one");
  builder.create_return(
      builder.create_add(builder.argument(0), builder.constant_i64(1)));

  if (auto built = builder.finish(); !built) {
    std::cerr << built.error().message << '\n';
    return 1;
  }
  auto session = execution::ExecutionSession::create(std::move(program));
  if (!session) {
    std::cerr << session.error().message << '\n';
    return 1;
  }
  auto result = session->call_i64("example", "add_one", {41});
  if (!result) {
    std::cerr << result.error().message << '\n';
    return 1;
  }
  std::cout << *result << '\n'; // 42
}
```

`Program` owns all IR nodes; moving it preserves node identity. `MIRBuilder` borrows that storage, latches the first error, and validates on `finish()`. Fallible APIs return `Result<T>`: `if (result)` checks success, `*result` and `result->member()` access the payload, and `result.error()` inspects diagnostics. Callable `FunctionHandle` and `DataHandle` objects retain the loaded program even after `ExecutionSession` is destroyed.

## Capabilities

- **Typed Register IR:** scalars, pointers, aggregate ABI blocks, 128-bit vectors, multiple return values, variadics, scoped dynamic stack allocations, module variables/data, cross-module symbols, and portable `.mir` text / `.bmir` binary serialization.
- **Middle-End Optimization (`O0`–`O3`):** inlining, internal SSA, GVN, copy propagation, dead code and dead store elimination, loop-invariant code motion (LICM), target-aware combines, analysis caching, stage observers, and custom `FunctionPass` / `ModulePass` pipelines.
- **Unified Execution:** interpreter (with instruction and call-depth budgets), eager JIT, lazy JIT, demand-driven basic-block versioning (BBV), per-function mixed engines, and C/C++ host function/data bindings in one session. JIT modes default to `O2`.
- **Native Code Generation:** instruction selection, copy coalescing, live-range register allocation, spill/edge rewriting, frame layout, machine encoding, relocations, and W^X `CodeMemoryProvider` management.
- **Portable SIMD128 & Opt-In SLP:** all standard WebAssembly Core 2.0 `SIMD128` operations (`i8x16`/`u8x16` through `i64x2`/`u64x2`, `f32x4`, `f64x2`) lowered to AArch64 NEON and x86_64 SSE2, plus opt-in basic-block SLP auto-vectorization (`options.vectorization.slp = true`).

## Documentation

| Guide | Description |
| --- | --- |
| [Documentation Index](docs/README.md) | Overview and reading guide |
| [IR, Error Handling, and `MIRBuilder`](docs/ir-and-builder.md) | `Result<T>`, `OptionalRef<T>`, `Program` lifetimes, types, control flow, memory, calls, and IR editing |
| [Execution, Host Bindings, and Code Memory](docs/execution-and-linking.md) | `ExecutionSession`, JIT/interpreter/BBV/mixed modes, C/C++ imports, callbacks, and `CodeMemoryProvider` |
| [Text and Binary Serialization](docs/serialization.md) | `.mir` text and `.bmir` binary codecs, resource limits, and C++ array embedding |
| [Optimization, Custom Passes, and SIMD128](docs/optimization-and-simd.md) | `O0`–`O3` passes, custom `PassManager` usage, `SIMD128` operations, and SLP vectorization |
| [Architecture and Machine Pipeline](docs/architecture.md) | Module layers, header invariants, target ABIs, and `MachineCompilation` stages |
| [Command-Line Utilities](tools/README.md) | `m2b`, `b2m`, `b2cpp`, `mir-bin-run`, and `mir-embedded-run` usage |
| [Benchmarks](benchmarks/README.md) | Microbenchmark targets, smoke runner, and Clang reference comparisons |

## Build and test

Requires a C++20 compiler and CMake 3.14+. Default script integration checks also require Python 3.8+.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2
ctest --test-dir build --output-on-failure --parallel 4
```

For multi-configuration generators such as Visual Studio, append `--config Release` to `cmake --build` and `-C Release` to `ctest`.

| CMake option | Default | Purpose |
| --- | --- | --- |
| `BUILD_SHARED_LIBS` | `OFF` | Build a shared library instead of a static library |
| `BUILD_TESTING` | `ON` | Build and register C++ and script tests |
| `MIRNEXT_BUILD_EXAMPLES` | `ON` | Build API examples under `examples/` |
| `MIRNEXT_BUILD_UTILITIES` | `ON` | Build `m2b`, `b2m`, `b2cpp`, and `mir-bin-run` |
| `MIRNEXT_BUILD_SCRIPT_TESTS` | `ON` | Register Python integration and architecture checks |
| `MIRNEXT_BUILD_BENCHMARKS` | `OFF` | Build C++ microbenchmarks under `benchmarks/` |
| `MIRNEXT_ENABLE_ASAN` | `OFF` | Compile and link with AddressSanitizer (GCC/Clang) |
| `MIRNEXT_ENABLE_NATIVE_EVIDENCE` | `OFF` | Build source-stamped platform acceptance audits |
| `MIRNEXT_EMBEDDED_HEADER` | `""` | Path to `b2cpp` header to build `mir-embedded-run` |

## CMake integration

Install MIRNext with `cmake --install build --prefix <prefix>`, then point `CMAKE_PREFIX_PATH` at `<prefix>`:

```cmake
cmake_minimum_required(VERSION 3.14)
project(MyJIT LANGUAGES CXX)
find_package(MIRNext CONFIG REQUIRED)
add_executable(my_jit main.cpp)
target_link_libraries(my_jit PRIVATE MIRNext::MIRNext)
```

Linking `MIRNext::MIRNext` propagates public include directories and the C++20 language requirement automatically. Public headers reside under [include/mirnext](include/mirnext).

## Examples

| Area | Examples |
| --- | --- |
| **Execution & Host Interop** | [native-interpreter.cpp](examples/native-interpreter.cpp), [interpreted-callback.cpp](examples/interpreted-callback.cpp), [native-session.cpp](examples/native-session.cpp), [mixed-engines.cpp](examples/mixed-engines.cpp), [execution-values.cpp](examples/execution-values.cpp) |
| **IR, Calls, Data & Scopes** | [native-calls.cpp](examples/native-calls.cpp), [native-variables.cpp](examples/native-variables.cpp), [native-expressions.cpp](examples/native-expressions.cpp), [native-cross-module.cpp](examples/native-cross-module.cpp), [native-stack-scope.cpp](examples/native-stack-scope.cpp) |
| **Passes, SSA & Analyses** | [native-simplify.cpp](examples/native-simplify.cpp), [native-inline.cpp](examples/native-inline.cpp), [native-analysis.cpp](examples/native-analysis.cpp), [native-ssa.cpp](examples/native-ssa.cpp), [native-address.cpp](examples/native-address.cpp), [native-cloning.cpp](examples/native-cloning.cpp), [native-gvn.cpp](examples/native-gvn.cpp) |
| **SIMD128 & Vectorization** | [native-simd.cpp](examples/native-simd.cpp), [native-vectorization.cpp](examples/native-vectorization.cpp) |
| **CodeGen, BBV & Code Memory** | [native-machine-ir.cpp](examples/native-machine-ir.cpp), [native-compile.cpp](examples/native-compile.cpp), [native-bbv.cpp](examples/native-bbv.cpp), [bbv-session.cpp](examples/bbv-session.cpp), [custom-code-memory.cpp](examples/custom-code-memory.cpp) |

## License

Licensed under the [MIT License](LICENSE). Original MIR and MIRNext attribution is recorded in [NOTICE](NOTICE); SIMD test fixture provenance is documented in [tests/SIMD/SOURCE](tests/SIMD/SOURCE).

# MIRNext

[![x86_64 CI](https://github.com/eirikr-zhong/mirnext/actions/workflows/x86_64-test.yml/badge.svg)](https://github.com/eirikr-zhong/mirnext/actions/workflows/x86_64-test.yml)
[![AArch64 Linux CI](https://github.com/eirikr-zhong/mirnext/actions/workflows/aarch64-test.yml/badge.svg)](https://github.com/eirikr-zhong/mirnext/actions/workflows/aarch64-test.yml)
[![Apple Silicon CI](https://github.com/eirikr-zhong/mirnext/actions/workflows/apple-aarch64-test.yml/badge.svg)](https://github.com/eirikr-zhong/mirnext/actions/workflows/apple-aarch64-test.yml)
![C++20](https://img.shields.io/badge/C%2B%2B-20-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**MIRNext** is a zero-dependency, embeddable C++20 compiler backend combining a typed register IR, an internal-SSA optimizer, a budgeted interpreter, and a lightweight native JIT for **x86_64** and **AArch64**.

Built for language VMs, query engines, and embeddable runtimes that need fast compilation and native code generation without LLVM's footprint, MIRNext compiles cleanly with `-fno-exceptions` and `-fno-rtti` and surfaces all errors through `Result<T>`.

```mermaid
flowchart LR
  Source["MIRBuilder / .mir · .bmir"] --> IR["ir::Program"]
  IR --> Opt["Transforms (O0–O3 · Internal SSA · SLP)"]
  Opt --> Session["ExecutionSession"]
  IR --> Session
  Session --> Interp["Interpreter"]
  Session --> JIT["Eager / Lazy / BBV JIT"]
```

## Highlights

- **Zero dependencies & zero C++ runtime overhead:** Single CMake target (`MIRNext::MIRNext`) in pure C++20; builds cleanly without exceptions or RTTI (`-fno-exceptions -fno-rtti` on GCC/Clang, `/EHs-c- /GR-` on MSVC).
- **Explicit LLVM-style `MIRBuilder` & typed register IR:** Supports scalars, pointers, aggregate ABI blocks, 128-bit vectors, multiple return values, variadics, scoped dynamic stack allocations, module globals, cross-module linking, and portable `.mir` text / `.bmir` binary serialization.
- **Middle-end optimizer (`O0`–`O3`):** Inlining, internal SSA construction/destruction, GVN, copy propagation, dead store and dead code elimination, LICM, target-aware combines, revision-cached analyses, stage observers, and custom `FunctionPass` / `ModulePass` pipelines.
- **Unified `ExecutionSession` with four execution engines:** Run modules via an interpreter (with instruction and call-depth budgets), eager JIT, lazy JIT, demand-driven basic-block versioning (BBV), or per-function mixed engines with C/C++ host bindings and W^X `CodeMemoryProvider` control.
- **Portable `SIMD128` & opt-in SLP vectorization:** Implements all 236 WebAssembly Core 2.0 `SIMD128` operations (`i8x16`/`u8x16` through `i64x2`/`u64x2`, `f32x4`, `f64x2`) lowered directly to x86_64 SSE2 and AArch64 NEON, plus opt-in basic-block SLP auto-vectorization (`options.vectorization.slp = true`).

## Supported platforms

| Architecture | Operating System | ABI | Vector ISA | CI Coverage |
| --- | --- | --- | --- | --- |
| `x86_64` | Linux, macOS | System V (`X86SysV`) | SSE2 | Debug & Release, Static & Shared |
| `x86_64` | Windows (MSVC) | Win64 (`X86Windows`)<sup>1</sup> | SSE2 | Debug & Release, Static & Shared |
| `AArch64` | Linux | AAPCS64 (`AArch64Linux`) | NEON | Debug & Release, Static & Shared |
| `AArch64` | macOS (Apple Silicon) | Darwin (`AArch64MacOS`) | NEON | Debug & Release, Static & Shared |

<sup>1</sup> Windows `x86_64` JIT supports a single return value per function; multiple return values remain supported in the interpreter and on System V / AArch64 targets.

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

- `Program` owns all IR nodes and preserves node identity when moved.
- `MIRBuilder` borrows `Program`, latches the first error, and validates on `finish()`.
- Fallible APIs return `Result<T>`: check `if (result)`, access values via `*result` or `result->member()`, and inspect diagnostics via `result.error()`.
- JIT modes default to `O2`. `FunctionHandle` and `DataHandle` retain the loaded program image even after `ExecutionSession` is destroyed.

## CMake integration

Linking `MIRNext::MIRNext` automatically propagates public include directories ([include/mirnext](include/mirnext)) and the C++20 standard requirement.

### As a subproject (`add_subdirectory` / `FetchContent`)

```cmake
include(FetchContent)
FetchContent_Declare(
  mirnext
  GIT_REPOSITORY https://github.com/eirikr-zhong/mirnext.git
  GIT_TAG        main
)
set(BUILD_TESTING OFF CACHE BOOL "" FORCE)
set(MIRNEXT_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(mirnext)

add_executable(my_jit main.cpp)
target_link_libraries(my_jit PRIVATE MIRNext::MIRNext)
```

### From an installed prefix (`find_package`)

Install with `cmake --install build --prefix <prefix>` and pass `-DCMAKE_PREFIX_PATH=<prefix>`:

```cmake
cmake_minimum_required(VERSION 3.14)
project(MyJIT LANGUAGES CXX)

find_package(MIRNext CONFIG REQUIRED)
add_executable(my_jit main.cpp)
target_link_libraries(my_jit PRIVATE MIRNext::MIRNext)
```

## Build and test

Requires a C++20 compiler and CMake 3.14+. Default script integration tests also require Python 3.8+.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2
ctest --test-dir build --output-on-failure --parallel 4
```

For multi-configuration generators such as Visual Studio, append `--config Release` to `cmake --build` and `-C Release` to `ctest`.

<details>
<summary>CMake build options</summary>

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
| `MIRNEXT_EMBEDDED_HEADER` | `""` | Path to a `b2cpp` header to build `mir-embedded-run` |

</details>

## Documentation

| Guide | Description |
| --- | --- |
| [Documentation Index](docs/README.md) | Overview and reading guide |
| [IR, Error Handling, and `MIRBuilder`](docs/ir-and-builder.md) | `Result<T>`, `OptionalRef<T>`, `Program` lifetimes, types, control flow, memory, calls, and IR editing |
| [Execution, Host Bindings, and Code Memory](docs/execution-and-linking.md) | `ExecutionSession`, interpreter/eager/lazy/BBV/mixed modes, C/C++ imports, callbacks, and `CodeMemoryProvider` |
| [Text and Binary Serialization](docs/serialization.md) | `.mir` text and `.bmir` binary codecs, resource limits, and C++ array embedding |
| [Optimization, Custom Passes, and SIMD128](docs/optimization-and-simd.md) | `O0`–`O3` passes, custom `PassManager` usage, `SIMD128` operations, and SLP vectorization |
| [Architecture and Machine Pipeline](docs/architecture.md) | Module layers, header invariants, target ABIs, and `MachineCompilation` stages |
| [Command-Line Utilities](tools/README.md) | `m2b`, `b2m`, `b2cpp`, `mir-bin-run`, and `mir-embedded-run` usage |
| [Benchmarks](benchmarks/README.md) | Microbenchmark targets, smoke runner, and Clang reference comparisons |

## Examples

| Area | Examples |
| --- | --- |
| **Execution & Host Interop** | [native-interpreter.cpp](examples/native-interpreter.cpp), [interpreted-callback.cpp](examples/interpreted-callback.cpp), [native-session.cpp](examples/native-session.cpp), [mixed-engines.cpp](examples/mixed-engines.cpp), [execution-values.cpp](examples/execution-values.cpp) |
| **IR, Calls, Data & Scopes** | [native-calls.cpp](examples/native-calls.cpp), [native-variables.cpp](examples/native-variables.cpp), [native-expressions.cpp](examples/native-expressions.cpp), [native-cross-module.cpp](examples/native-cross-module.cpp), [native-stack-scope.cpp](examples/native-stack-scope.cpp) |
| **Passes, SSA & Analyses** | [native-simplify.cpp](examples/native-simplify.cpp), [native-inline.cpp](examples/native-inline.cpp), [native-analysis.cpp](examples/native-analysis.cpp), [native-ssa.cpp](examples/native-ssa.cpp), [native-address.cpp](examples/native-address.cpp), [native-cloning.cpp](examples/native-cloning.cpp), [native-gvn.cpp](examples/native-gvn.cpp) |
| **SIMD128 & Vectorization** | [native-simd.cpp](examples/native-simd.cpp), [native-vectorization.cpp](examples/native-vectorization.cpp) |
| **CodeGen, BBV & Code Memory** | [native-machine-ir.cpp](examples/native-machine-ir.cpp), [native-compile.cpp](examples/native-compile.cpp), [native-bbv.cpp](examples/native-bbv.cpp), [bbv-session.cpp](examples/bbv-session.cpp), [custom-code-memory.cpp](examples/custom-code-memory.cpp) |

## Relationship to upstream MIR

MIRNext is an independently maintained C++20 implementation derived from Vladimir Makarov's [MIR Project](https://github.com/vnmakarov/mir). While preserving the portable `.mir` / `.bmir` wire format and lightweight JIT philosophy, MIRNext replaces the legacy C architecture with a unified C++20 library, explicit `MIRBuilder` APIs, `Result<T>` diagnostics, WebAssembly Core 2.0 `SIMD128` + SLP vectorization, and Basic-Block Versioning (BBV) focused exclusively on `x86_64` and `AArch64`. MIRNext is not affiliated with, sponsored by, or endorsed by the original MIR Project maintainers.

## License

Licensed under the [MIT License](LICENSE). Original MIR and MIRNext attribution is recorded in [NOTICE](NOTICE); SIMD test fixture provenance is documented in [tests/SIMD/SOURCE](tests/SIMD/SOURCE).

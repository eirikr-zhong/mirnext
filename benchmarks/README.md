# Benchmarks

Native C++ microbenchmarks measure MIRNext IR construction, serialization, middle-end passes, SIMD/SLP vectorization, machine code generation stages, interpreter dispatch, and JIT compilation/execution latency.

---

## Building and Running

Enable `MIRNEXT_BUILD_BENCHMARKS` in a `Release` build:

```sh
cmake -S . -B build-bench -DCMAKE_BUILD_TYPE=Release -DMIRNEXT_BUILD_BENCHMARKS=ON
cmake --build build-bench --parallel 2
```

Run the quick smoke check across classic workloads and format I/O:

```sh
python3 benchmarks/Run.py --build build-bench
```

---

## Benchmark Executables

| Category | Executables | Focus |
| --- | --- | --- |
| **IR & Serialization** | `mirnext_builder_benchmark`, `mirnext_ir_benchmark`, `mirnext_data_uses_benchmark`, `mirnext_serialization_benchmark`, `mirnext_format_io_benchmark` | `MIRBuilder` throughput, IR cloning/traversal, and text/binary encode & decode |
| **Middle-End Optimization** | `mirnext_ssa_benchmark`, `mirnext_ssa_memory_benchmark`, `mirnext_cloning_benchmark`, `mirnext_gvn_benchmark`, `mirnext_dse_benchmark`, `mirnext_dce_benchmark`, `mirnext_jump_benchmark`, `mirnext_optimization_benchmark` | SSA construction/destruction, GVN, dead store/code elimination, jump threading, and full `O0`–`O3` pipelines |
| **SIMD128 & Vectorization** | `mirnext_simd_benchmark`, `mirnext_vectorization_benchmark` | Explicit `v128` lowering on NEON/SSE2 and scalar-vs-SLP compile/execution trade-offs |
| **Machine CodeGen** | `mirnext_machine_ir_benchmark`, `mirnext_machine_analysis_benchmark`, `mirnext_machine_patterns_benchmark`, `mirnext_coalescing_benchmark`, `mirnext_assignment_benchmark`, `mirnext_register_rewrite_benchmark`, `mirnext_post_allocation_benchmark`, `mirnext_encoding_benchmark`, `mirnext_code_publication_benchmark` | Instruction selection, liveness, register allocation, rewriting, encoding, and W^X code publication |
| **Runtime & Reference Suites** | `mirnext_classic_benchmark`, `mirnext_interpreter_benchmark`, `mirnext_execution_session_benchmark`, `mirnext_jit_compilation_benchmark`, `mirnext_jit_execution_benchmark` | Interpreter throughput, session startup, eager/lazy/BBV latency, and JIT steady-state execution vs compiled C++ references |

---

## Clang Reference Comparison

`benchmarks/ClangCompilation.py` measures fresh `clang -O3` compilation times and verifies output equivalence against the C++ reference kernels in `JITExecutionReference.cpp`. Reference snapshots for Apple Silicon (`arm64-macos`) are archived under `benchmarks/results/`.

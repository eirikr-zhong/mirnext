# Examples

Runnable C++20 API examples built by default (`MIRNEXT_BUILD_EXAMPLES=ON`).

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2
```

| Area | Examples |
| --- | --- |
| **Execution & Host Interop** | [native-interpreter.cpp](native-interpreter.cpp), [interpreted-callback.cpp](interpreted-callback.cpp), [native-session.cpp](native-session.cpp), [mixed-engines.cpp](mixed-engines.cpp), [execution-values.cpp](execution-values.cpp) |
| **IR, Calls, Data & Scopes** | [native-calls.cpp](native-calls.cpp), [native-variables.cpp](native-variables.cpp), [native-expressions.cpp](native-expressions.cpp), [native-cross-module.cpp](native-cross-module.cpp), [native-stack-scope.cpp](native-stack-scope.cpp) |
| **Passes, SSA & Analyses** | [native-simplify.cpp](native-simplify.cpp), [native-inline.cpp](native-inline.cpp), [native-analysis.cpp](native-analysis.cpp), [native-ssa.cpp](native-ssa.cpp), [native-address.cpp](native-address.cpp), [native-cloning.cpp](native-cloning.cpp), [native-gvn.cpp](native-gvn.cpp) |
| **SIMD128 & Vectorization** | [native-simd.cpp](native-simd.cpp), [native-vectorization.cpp](native-vectorization.cpp) |
| **CodeGen, BBV & Code Memory** | [native-machine-ir.cpp](native-machine-ir.cpp), [native-compile.cpp](native-compile.cpp), [native-bbv.cpp](native-bbv.cpp), [bbv-session.cpp](bbv-session.cpp), [custom-code-memory.cpp](custom-code-memory.cpp) |

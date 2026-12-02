# Optimization, Custom Passes, and SIMD128

Headers:
- `<mirnext/Transforms/Optimization.hpp>`
- `<mirnext/Transforms/PassManager.hpp>`
- `<mirnext/Transforms/Vectorization.hpp>`
- `<mirnext/Analysis/AnalysisManager.hpp>`
- `<mirnext/IR/Builder.hpp>`

---

## 1. Standard Optimization Pipeline (`O0`–`O3`)

`ExecutionSession` runs `OptimizationLevel::O2` automatically in JIT modes unless `ExecutionOptions::optimization` is customized. You can also optimize a `Program` or `Module` ahead of time into an independently owned `transforms::OptimizedProgram`:

```cpp
#include <mirnext/Transforms/Optimization.hpp>

mirnext::transforms::OptimizationOptions options{
    .level = mirnext::transforms::OptimizationLevel::O3,
    .observer = [](const mirnext::transforms::OptimizationSnapshot& snap) -> mirnext::Result<void> {
      if (snap.phase == mirnext::transforms::PassEvent::Phase::After &&
          snap.statistics.transformations > 0) {
        std::cout << mirnext::transforms::pass_name(snap.statistics.pass) << " on "
                  << snap.statistics.function << ": "
                  << snap.statistics.transformations << " edits\n";
      }
      return {};
    },
};

MIRNEXT_TRY_VALUE(optimized, mirnext::transforms::optimize(std::move(program), options));
MIRNEXT_TRY_VALUE(session, mirnext::execution::ExecutionSession::create(std::move(optimized)));
```

### Built-In Optimization Stages (`PassId`)

SSA form is constructed internally for middle-end optimization and lowered back to canonical register IR (`DestroySSA`) before code generation or serialization:

- **Preparation & Inlining:** `Materialize` (stack scopes & register storage), `Simplify`, `Inline`, `BuildCFG`, `CloneBlocks`
- **SSA Middle-End:** `BuildSSA`, `TransformAddresses`, `GVN` (global value numbering & memory aliasing), `CopyPropagation`, `DeadStores`, `SSADeadCode`
- **Loop & Register-Pressure Passes:** `BuildLoops`, `LICM` (loop-invariant code motion), `PressureRelief`
- **Vectorization & Combines:** `SLPVectorize` (opt-in), `VectorCombine` (opt-in or post-SLP), `ConventionalSSA`, `SSACombine`
- **Exit:** `DestroySSA`, `JumpOptimization`

---

## 2. Custom Passes and Analysis Caching

Embedders can run individual built-in passes (such as `SimplifyPass`, `InlinePass`, `GVNPass`, `SLPVectorizePass`, `VectorCombinePass`) or author custom `FunctionPass` and `ModulePass` classes using `<mirnext/Transforms/PassManager.hpp>`:

```cpp
#include <mirnext/Analysis/FunctionGraph.hpp>
#include <mirnext/Transforms/PassManager.hpp>

class MyAuditPass final : public mirnext::transforms::FunctionPass {
 public:
  std::string_view name() const noexcept override { return "my-audit"; }

  mirnext::Result<mirnext::transforms::PassResult> run(
      mirnext::ir::MIRBuilder& builder,
      mirnext::analysis::FunctionAnalysisManager& analyses) override {
    auto cfg = analyses.get<mirnext::analysis::FunctionGraphAnalysis>();
    if (!cfg) return cfg.error();
    // Mutate via `builder` if needed; PassManager calls builder.finish() and
    // invalidates non-preserved analyses automatically.
    return mirnext::transforms::PassResult{
        .transformations = 0,
        .preserved = mirnext::analysis::PreservedAnalyses::all(),
    };
  }
};
```

Run passes over a `Function`, `Module`, or `Program` via `FunctionPassManager` or `ModulePassManager`. See [examples/native-simplify.cpp](../examples/native-simplify.cpp) and [examples/native-analysis.cpp](../examples/native-analysis.cpp).

---

## 3. Portable `SIMD128` Operations

MIRNext supports fixed-width 128-bit vectors across all engines (interpreter, eager/lazy JIT, BBV) and serialization formats, lowered natively to **AArch64 NEON** and **x86_64 SSE2** without requiring AVX, SSE4, or runtime CPU feature dispatch.

### Vector Types

Constructed via `Type::vector128(element, lanes)`:
- **Signed integers:** `I8`×16, `I16`×8, `I32`×4, `I64`×2
- **Unsigned integers:** `U8`×16, `U16`×8, `U32`×4, `U64`×2
- **Floating-point:** `F32`×4, `F64`×2

### Operation Inventory (WebAssembly Core 2.0 SIMD128)

All 236 standard WebAssembly Core 2.0 SIMD128 operations map to typed `MIRBuilder` methods (note: MIRNext provides the IR and codegen operations, not a Wasm binary loader or linear-memory sandbox):

| Category | `MIRBuilder` Methods |
| --- | --- |
| Constants, splats & lanes | `constant_vector`, `create_vector_splat`, `create_extract_lane`, `create_insert_lane`, `create_shuffle`, `create_swizzle` |
| Arithmetic & bitwise | `create_add`, `create_sub`, `create_mul`, `create_div` (FP), `create_neg`, `create_abs`, `create_and`, `create_or`, `create_xor`, `create_bit_not`, `create_andnot`, `create_bitselect` |
| Shifts & bit counts | `create_shl`, `create_shr` (shift count modulo lane width), `create_popcount` (`i8x16`/`u8x16`), `create_any_true`, `create_all_true`, `create_bitmask` |
| Comparisons | `create_eq`, `create_ne`, `create_lt`, `create_le`, `create_gt`, `create_ge` (yield unsigned lane masks via `type.vector_mask_type()`) |
| Saturation & rounding | `create_add_sat`, `create_sub_sat`, `create_avgr`, `create_q15mulr_sat`, `create_min`, `create_max`, `create_pmin`, `create_pmax`, `create_sqrt`, `create_ceil`, `create_floor`, `create_trunc`, `create_nearest` |
| Widening, narrowing & dot | `create_extend(v, VectorHalf)`, `create_extmul(a, b, VectorHalf)`, `create_extadd_pairwise`, `create_narrow_sat(a, b, dst_type)`, `create_dot` (`i16x8` → `i32x4`) |
| Conversions & bitcasts | `create_bitcast(v, type)`, `create_convert(v, type)`, `create_convert_low(v, type)`, `create_convert_zero(v, type)`, `create_trunc_sat(v, type)`, `create_trunc_sat_zero(v, type)` |
| Vector & narrow memory | `create_load`, `create_store` (unaligned `v128`), `create_load_extend`, `create_load_splat`, `create_load_zero`, `create_load_lane`, `create_store_lane` |

### Key Semantic Guarantees

- **Signedness from Type:** Signed vs unsigned integer operations are selected by the `VectorElement` signedness of the input `Value` (except unsigned `create_narrow_sat`, which narrows signed wider lanes with unsigned saturation per SIMD128 rules).
- **Floating-Point Determinism:** `create_min`/`create_max` propagate canonical quiet NaNs and order `-0.0 < +0.0`; `create_pmin`/`create_pmax` preserve exact operand bits; `create_nearest` rounds ties-to-even regardless of host rounding mode.
- **Register-Only Lowering:** Operations without a single SSE2 or NEON instruction (such as SSE2 `i64x2` multiply/compare, dynamic `swizzle`, or Q15 multiply) lower to multi-instruction register sequences without creating hidden stack temporaries.

See [examples/native-simd.cpp](../examples/native-simd.cpp).

---

## 4. Opt-In SLP Auto-Vectorization

At `O2` and `O3`, MIRNext can pack isomorphic scalar computation trees ending in contiguous basic-block stores into `SIMD128` operations:

```cpp
mirnext::transforms::OptimizationOptions opt;
opt.level = mirnext::transforms::OptimizationLevel::O2;
opt.vectorization.slp = true;     // Runs SLPVectorizePass + VectorCombinePass + SSADeadCode
opt.vectorization.combine = true; // Optional standalone cleanup when slp is false
```

### Scope and Safety Rules

- **Basic-Block SLP:** Packs full 128-bit lanes of integer `add`/`sub`/`neg`/bitwise/legal `mul` and `f32`/`f64` `add`/`sub`/`mul`/`div`/`neg` fed by contiguous loads, constants, or broadcasts.
- **Exact Memory & FP Semantics:** Verifies memory dependencies using constant SSA address offsets and MIR alias classes (distinct pointers alone are *not* assumed non-aliasing). Preserves per-lane floating-point operation order—no FP reassociation, FMA contraction, loop-iteration widening, reductions, or runtime alias checks.
- **Cost & Compile-Time Budgets:** `target::VectorCostModel` requires a strict estimated saving on the target (`NEON` or `SSE2`) before replacing scalar instructions (for example, rejecting unprofitable 2-lane `i64` multiplies). `VectorizationOptions` caps JIT compile time via `max_pack_nodes` (128), `max_block_packs` (64), and `max_store_distance` (256), retaining scalar IR whenever a budget is reached.

See [examples/native-vectorization.cpp](../examples/native-vectorization.cpp).

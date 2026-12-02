# Text and Binary Serialization

Headers:
- `<mirnext/Serialization/Format.hpp>`
- `<mirnext/Serialization/BinaryProtocol.hpp>`
- `<mirnext/Transforms/Optimization.hpp>`

MIRNext reads and writes both portable `.mir` text and compact `.bmir` binary streams. Deserialized programs are ordinary, independently owned `ir::Program` instances that can be inspected, edited, optimized, re-serialized, or loaded into `ExecutionSession`.

---

## 1. Portable MIR Text Format

```cpp
#include <mirnext/Serialization/Format.hpp>

mirnext::Result<std::string> round_trip_text(std::string_view source) {
  MIRNEXT_TRY_VALUE(program, mirnext::serialization::parse_text(source, {
      .source_name = "input.mir",
      .max_tokens = 4 * 1024 * 1024,
      .max_instructions = 1024 * 1024,
  }));
  return mirnext::serialization::write_text(program);
}
```

### Text Semantics vs `ir::dump`

- **`serialization::write_text(program)`** produces portable MIR text suitable for `parse_text` and external MIR tooling:
  - Normalizes symbol/register spellings and signed integer formatting.
  - Materializes scoped stack allocations on a temporary copy when needed without mutating your source `Program`.
  - Rejects unrepresentable floating-point payloads (such as non-canonical NaN payload bits) with an explicit `Error` rather than silently losing bits.
- **`ir::dump(program)` / `ir::dump(function)`** (`<mirnext/IR/IR.hpp>`) produces a diagnostic dump for debugging and compiler inspection (including internal SSA or unmaterialized views) and is not intended as a wire format.

---

## 2. Binary Format (`.bmir`)

Binary serialization preserves exact operand modes, floating-point bit patterns (including non-canonical NaNs), and `SIMD128` vector constants/opcodes.

```cpp
#include <mirnext/Serialization/Format.hpp>

// Encode (compressed by default; pass BinaryEncoding::Raw for uncompressed bytes):
MIRNEXT_TRY_VALUE(bytes, mirnext::serialization::write_binary(program));

// Decode with bounded resource limits:
MIRNEXT_TRY_VALUE(decoded, mirnext::serialization::read_binary(bytes, {
    .encoding = mirnext::serialization::BinaryEncoding::Compressed,
    .source_name = "module.bmir",
    .max_bytes = 256 * 1024 * 1024,
    .max_strings = 4 * 1024 * 1024,
    .max_instructions = 1024 * 1024,
}));
```

- **`BinaryEncoding::Compressed`** (default) applies built-in stream compression.
- **`BinaryEncoding::Raw`** writes the uncompressed binary protocol directly.
- **`read_binary`** enforces `max_bytes`, `max_strings`, and `max_instructions` to guard against malformed or adversarial inputs.
- Internal optimizer state (SSA `PHI` nodes, machine IR, and runtime relocation state) is never leaked into the binary format.

### Serializing Pre-Optimized Programs

`transforms::OptimizedProgram` exposes convenience wrappers directly:

```cpp
MIRNEXT_TRY_VALUE(optimized, mirnext::transforms::optimize(program));
MIRNEXT_TRY_VALUE(text, optimized.write_text());
MIRNEXT_TRY_VALUE(bmir, optimized.write_binary());
```

---

## 3. Embedding Precompiled Binary IR in C++ Applications

To ship prebuilt MIR modules inside a C++ binary without parsing text at startup:

1. Convert `.mir` to `.bmir` with `m2b`, then emit a C++ header containing an `inline constexpr std::uint8_t` array with `b2cpp`:
   ```sh
   build/m2b < module.mir > module.bmir
   build/b2cpp < module.bmir > module_bmir.inc
   ```
2. Decode directly from read-only memory at runtime with `serialization::read_binary(std::as_bytes(std::span(embedded_bytes)))` and pass the resulting `Program` into `ExecutionSession::create`.

For standalone command-line execution and the `mir-embedded-run` CMake target, see [tools/README.md](../tools/README.md).

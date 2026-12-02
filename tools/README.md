# Command-Line Utilities

These command-line utilities build by default (`MIRNEXT_BUILD_UTILITIES=ON`) and link directly against `MIRNext::MIRNext` for serialization, linking, interpretation, and JIT execution. All diagnostics are written to `stderr` with a non-zero exit code; binary `stdin`/`stdout` streams are supported on Unix and Windows.

---

## Commands Overview

| Command | Input / Output | Purpose |
| --- | --- | --- |
| `m2b` | `stdin` (`.mir`) → `stdout` (`.bmir`) | Assemble portable MIR text into compressed binary MIR |
| `b2m` | `stdin` (`.bmir`) → `stdout` (`.mir`) | Disassemble binary MIR into canonical MIR text |
| `b2cpp` | `stdin` (`.bmir`) → `stdout` (`.inc`) | Validate and emit an `inline constexpr std::uint8_t` C++ byte array |
| `mir-bin-run` | `<file.bmir> <argv0> [args...]` | Load, link, and execute a binary MIR program's `main` function |
| `mir-embedded-run` | `[args...]` | Optional target built when `-DMIRNEXT_EMBEDDED_HEADER=...` is set |

```sh
build/m2b < program.mir > program.bmir
build/b2m < program.bmir > canonical.mir
build/b2cpp < program.bmir > program.inc
build/mir-bin-run program.bmir program arg1 arg2
```

---

## Running Binary Programs (`mir-bin-run`)

`mir-bin-run` preserves binfmt-style argument forwarding:
1. The first argument is the path to the `.bmir` file.
2. The second argument becomes `argv[0]` inside the MIR program.
3. Remaining arguments and the host environment (`envp`) are forwarded to `main`.

The loaded program must define exactly one `main` function returning an integer exit code with one of the signatures `()`, `(argc, argv)`, or `(argc, argv, envp)` (`i32`/`i64` for `argc`; `p`/`i64`/`u64` for `argv` and `envp`).

### Environment Variables

| Variable | Values / Format | Description |
| --- | --- | --- |
| `MIRNEXT_MODE` | `lazy` (default), `gen`, `interp`, `bbv` | Selects lazy JIT, eager JIT, interpreter, or basic-block versioning. Unknown values fail with a diagnostic. JIT modes optimize at `O2`; `interp` publishes native callback entries automatically. |
| `MIRNEXT_LIBS` | `:`-separated on Unix, `;`-separated on Windows | Additional dynamic libraries searched for unresolved imports (accepts full paths, filenames, or bare names expanded to `lib<name>.dylib`, `lib<name>.so`, or `<name>.dll`). |
| `MIRNEXT_LIB_DIRS` | `:`-separated on Unix, `;`-separated on Windows | Directories searched before system library paths (`LD_LIBRARY_PATH` is also consulted). Loaded libraries stay open until the `ExecutionSession` and generated code are destroyed. |

### Host Import Resolution Rules

`mir-bin-run` derives each external host function's signature from its typed MIR import or direct call prototype:
- Conflicting prototypes across modules are rejected before execution.
- Untyped, address-only imports carry no ABI contract and fail with a diagnostic. Embedders needing custom host function or data bindings should use `ExecutionOptions::link.resolve` in C++ (see [docs/execution-and-linking.md](../docs/execution-and-linking.md)).

---

## Format Rules and Resource Limits

- **Text vs Binary:** `m2b` / `b2m` retain the MIR wire protocol. Text normalizes signed integer spellings and rejects unrepresentable NaN payloads; binary preserves exact operand modes and bit patterns (see [docs/serialization.md](../docs/serialization.md)).
- **Bounded Streams:** Input streams are buffered and capped at **256 MiB** prior to format-level token, string, and instruction limits. `b2cpp` validates and re-encodes its input in memory without creating shared temporary files.

---

## Building a Self-Contained Embedded Runner (`mir-embedded-run`)

Generate a header with `b2cpp` and pass its absolute path via `MIRNEXT_EMBEDDED_HEADER`:

```sh
cmake -S . -B build-embedded \
  -DBUILD_TESTING=OFF \
  -DMIRNEXT_BUILD_EXAMPLES=OFF \
  -DMIRNEXT_EMBEDDED_HEADER=/absolute/path/to/program.inc
cmake --build build-embedded --target mir-embedded-run --parallel 2
MIRNEXT_MODE=lazy build-embedded/mir-embedded-run arg1 arg2
```

Unlike `mir-bin-run`, `mir-embedded-run` uses its own executable path as `argv[0]` and forwards all command-line arguments directly to the embedded `main`.

# bdoctor

Environment and workspace preflight diagnostics for Blood development.

Checks:
- `blood` toolchain version
- C/LLVM compiler (`$BLOOD_CC` or `clang`) and minimum version requirements (Clang >= 16, Apple Clang >= 17)
- `wasm-ld` availability (optional by default, required with `--wasm`)
- `git` availability
- Current project / workspace manifest (`package.blood` or `workspace.blood`)

## Usage

```sh
blood run bdoctor.main -- --dir .
blood run bdoctor.main -- --json --wasm
blood build bdoctor.main -o /tmp/bdoctor
```

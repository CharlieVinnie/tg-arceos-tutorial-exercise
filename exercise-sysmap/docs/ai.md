# AI Implementation Notes — exercise-sysmap

## What was done

Implemented `sys_mmap` in `src/syscall.rs`. The function:

1. Parses `prot` and `flags` into `MappingFlags` using the existing bitflags types.
2. Page-aligns the requested length.
3. Picks a user-space virtual address from a simple bump allocator starting at `0x2000_0000`.
4. Maps the region in the user address space via `USER_ASPACE` with `map_alloc`.
5. For file-backed mappings (non-anonymous, valid fd), reads the file content at the given offset using `read_at` and writes it into the mapped region.
6. Returns the mapped address.

## Hurdles

### Musl cross-compilers

The exercise requires musl cross-compilation toolchains to build the C payload. Only `x86_64-linux-musl-gcc` was installed (without `strip`). Had to install full toolchains from musl.cc for riscv64, aarch64, x86_64, and a separate loongarch64 toolchain from github.com/loong64/cross-tools (musl.cc doesn't host loongarch64). The loongarch64 toolchain uses the triple `loongarch64-unknown-linux-musl` so symlinks were needed to match xtask's expected `loongarch64-linux-musl-gcc` name.

## Test results

All four architectures pass:

```
riscv64     ✓
x86_64      ✓
aarch64     ✓
loongarch64 ✓
```

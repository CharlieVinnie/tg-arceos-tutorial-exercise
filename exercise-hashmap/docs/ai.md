# AI Implementation Notes — exercise-hashmap

## What was done

Added `HashMap` (and `HashSet`) support to `axstd` so that `std::collections::HashMap` works in the ArceOS `no_std` environment.

### Changes

1. Vendored `axstd` locally via `cargo clone axstd@0.3.0-preview.1`.
2. Added `hashbrown` as a dependency with `default-hasher` feature (pulls in `foldhash` for a no_std-compatible default hasher).
3. Replaced the direct `alloc::collections` re-export in `axstd/src/lib.rs` with a custom `collections` module that re-exports `alloc::collections::*` plus `hashbrown::{HashMap, HashSet}`.
4. Switched `exercise-hashmap/Cargo.toml` to use the local `axstd` path dependency.

## Hurdles

### `hashbrown::HashMap::new()` requires a default hasher

The initial attempt used `hashbrown` without the `default-hasher` feature. This meant `HashMap` had no `new()` method (it needs `S: Default`). Enabling the `default-hasher` feature brings in `foldhash`, which provides a `no_std`-compatible `DefaultHashBuilder` and makes `HashMap::new()` work out of the box.

## Test results

All four architectures pass:

```
riscv64     ✓
x86_64      ✓
aarch64     ✓
loongarch64 ✓
```

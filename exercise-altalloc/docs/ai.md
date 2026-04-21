# AI Implementation Notes — exercise-altalloc

## What was done

Implemented the `EarlyAllocator` bump allocator in `modules/bump_allocator/src/lib.rs`.
It implements all three required traits: `BaseAllocator`, `ByteAllocator`, and `PageAllocator`.

The allocator uses a double-ended strategy on a single contiguous memory region:

- Byte allocations grow forward from `b_pos`.
- Page allocations grow backward from `p_pos`.
- A `count` tracks live byte allocations; when it drops to zero the byte region resets (classic bump reclaim).
- Page allocations are never freed.

## Hurdles

### 1. `add_memory` and disjoint free regions

The initial implementation returned `Err(NoMemory)` from `add_memory`, which worked on riscv64 and loongarch64 (single free region after `.bss`) but panicked on x86_64 and aarch64 where the runtime discovers multiple disjoint free memory regions and calls `add_memory` for each extra one.

### 2. Naïve range extension caused page faults

The first fix tried to extend `[start, end)` to cover any added region, even non-contiguous ones. On x86_64 the two free regions (`0x100000–0x200000` and `0x272000–0x7fdf000`) have kernel code sitting in the gap. Extending the bump range to cover both meant the allocator could hand out addresses inside the kernel's `.text`/`.rodata`/`.data` sections, causing a write page fault.

### 3. Final fix — ignore non-contiguous regions

The solution: only extend the range when the new region is exactly contiguous with the current boundaries. Non-contiguous regions are accepted (return `Ok(())`) but not used. This is safe because the runtime always calls `init` with the largest (post-`.bss`) free region, so the small extra regions are expendable.

## Test results

All four architectures pass:

```
riscv64    ✓
x86_64     ✓
aarch64    ✓
loongarch64 ✓
```

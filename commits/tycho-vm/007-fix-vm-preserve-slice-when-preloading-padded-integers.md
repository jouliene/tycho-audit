<!-- Series position 7 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/6b1f04f466ffd66d8a6d5534530926ac96883b62 -->
# fix(vm): preserve slice when preloading padded integers

Commit: [`6b1f04f466`](https://github.com/jouliene/tycho-vm/commit/6b1f04f466ffd66d8a6d5534530926ac96883b62)


Problem: PLDUZ advances a slice even though it is a preload operation.
A contract can execute it before another read from the same slice.

Impact: The next operation sees the wrong data position and produces a
different VM result.

Fix: Read the padded integer without consuming the slice. Keep the
integer value and gas behavior of valid reads unchanged.

Compatibility: Subsequent slice reads after PLDUZ now use the original
position.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

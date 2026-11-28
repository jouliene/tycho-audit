<!-- Series position 4 of 8 in tycho-types. Published commit: https://github.com/jouliene/tycho-types/commit/66d57b72a06fcb15a53366e2bcded42a27bc10b1 -->
# fix(cell): prevent overflow in builder capacity checks

Commit: [`66d57b72a0`](https://github.com/jouliene/tycho-types/commit/66d57b72a06fcb15a53366e2bcded42a27bc10b1)


Problem: Builder capacity checks add narrow bit counts before comparing them
with the cell limit. A caller can supply a large bit request that wraps.

Impact: A wrapped check can permit a write beyond the fixed cell buffer or
silently truncate a large source to zero bits.

Fix: Compare widened counts and cap source bits before narrowing. Keep
ordinary in-range cell construction unchanged.

Compatibility: No wire or stored-format change is introduced.

## Verification

- Per-commit build: `cargo check --tests with the sibling tycho-crypto patch; fixture commit also checked with --all-features` — passed on the test server.
- Series tip: `cargo test --all-features (233 unit tests, 9 doctests)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

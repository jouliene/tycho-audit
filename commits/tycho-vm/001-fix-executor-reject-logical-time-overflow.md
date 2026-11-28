<!-- Series position 1 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/80f9935ff19d823b83ec12811309373ebeb49187 -->
# fix(executor): reject logical-time overflow

Commit: [`80f9935ff1`](https://github.com/jouliene/tycho-vm/commit/80f9935ff19d823b83ec12811309373ebeb49187)


Problem: Transaction logical-time arithmetic can wrap near u64::MAX.
A crafted account or transaction state can reach this boundary.

Impact: The executor can assign an invalid logical time to generated
messages or transaction phases.

Fix: Check each addition and reject the overflowing transition. Keep
the existing terminal policy for ordinary in-range times.

Compatibility: Transactions at the overflow boundary now fail.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

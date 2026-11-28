<!-- Series position 12 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/e648255cb8d3b135f5077b6ed5290f9020d7edd0 -->
# fix(vm): validate stack ranges before variable gas

Commit: [`e648255cb8`](https://github.com/jouliene/tycho-vm/commit/e648255cb8d3b135f5077b6ed5290f9020d7edd0)


Problem: Variable-gas stack opcodes can charge gas before checking depth,
and an empty block-swap range can bypass the expected range validation.
A contract can select these operands.

Impact: Invalid operations consume the wrong gas or execute with an
inconsistent stack-range result.

Fix: Check depth and empty ranges before variable work. Valid stack
operations retain their gas and results.

Compatibility: Invalid stack operations may now fail earlier with the
correct stack error and gas charge.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

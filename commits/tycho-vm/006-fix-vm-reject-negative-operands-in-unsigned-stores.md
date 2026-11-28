<!-- Series position 6 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/9e9d57cb145116030f3b2357641ed74f05ec8bca -->
# fix(vm): reject negative operands in unsigned stores

Commit: [`9e9d57cb14`](https://github.com/jouliene/tycho-vm/commit/9e9d57cb145116030f3b2357641ed74f05ec8bca)


Problem: Unsigned cell and dictionary operations accept negative stack
integers through conversion paths. A contract can invoke these opcodes.

Impact: The VM can encode a value as an unintended unsigned bit pattern
instead of raising a range error.

Fix: Reject negative operands and preserve the original varint operand
order. Nonnegative operands retain their encoding.

Compatibility: Affected opcode results change for negative operands.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

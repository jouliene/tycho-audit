<!-- Series position 11 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/ee99a0a461529190ba22cdd32b3fa757e3be0ff7 -->
# fix(vm): allow reversing an empty stack range

Commit: [`ee99a0a461`](https://github.com/jouliene/tycho-vm/commit/ee99a0a461529190ba22cdd32b3fa757e3be0ff7)


Problem: The reverse opcode rejects a zero-length range at the stack
bottom even though reversing zero elements is valid. A contract can call it.

Impact: The VM raises a stack error for a no-op operation.

Fix: Permit the empty range and keep non-empty reverse bounds unchanged.

Compatibility: Empty-range reverse now succeeds.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

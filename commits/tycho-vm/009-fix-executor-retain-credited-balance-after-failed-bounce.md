<!-- Series position 9 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/d820b78881d803f968bf8e75250cc9b0e5b8646d -->
# fix(executor): retain credited balance after failed bounce

Commit: [`d820b78881`](https://github.com/jouliene/tycho-vm/commit/d820b78881d803f968bf8e75250cc9b0e5b8646d)


Problem: A storage-phase deletion followed by a failed bounce can discard
value already credited to the account. A sender can trigger this transaction.

Impact: Account accounting loses funds or records the wrong destroyed state.

Fix: Retain the credited balance and preserve the original destroyed-flag
semantics across the failure path.

Compatibility: Failed-bounce transaction balances and state flags change
for the affected case.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

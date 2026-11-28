<!-- Series position 2 of 2 in cassadilia. Published commit: https://github.com/jouliene/cassadilia/commit/a6b76a26378db90e697d3e4c276ecb0981a8c1f7 -->
# fix(wal): release inherited database locks on close

Commit: [`a6b76a2637`](https://github.com/jouliene/cassadilia/commit/a6b76a26378db90e697d3e4c276ecb0981a8c1f7)


Problem: A forked child inherits the database lock descriptor and can keep
it open after the parent closes the database. Process-kill tests expose it.

Impact: Another process can be refused access with a stale in-use lock,
including during recovery after a child exits out of order.

Fix: Release the inherited descriptor when closing the child database
handle. Keep normal in-process and cross-process exclusion unchanged.

Compatibility: No wire or stored-format change is introduced.

## Verification

- Per-commit build: `cargo check --tests` — passed on the test server.
- Series tip: `cargo test (105 passed, 3 ignored)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

<!-- Series position 8 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/419bc9b7e9cc7e437854696ce70517c949931bb6 -->
# fix(vm): honor continuation argument count on execute

Commit: [`419bc9b7e9`](https://github.com/jouliene/tycho-vm/commit/419bc9b7e9cc7e437854696ce70517c949931bb6)


Problem: Execution without an explicit argument count ignores nargs stored
in the continuation. A contract can call such a continuation.

Impact: The VM transfers the wrong stack items into the call and can
produce an incorrect contract result.

Fix: Use the continuation's argument count for this execute path. Calls
with an explicit argument count keep their behavior.

Compatibility: Affected continuation calls now consume the declared
number of arguments.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

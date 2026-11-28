<!-- Series position 10 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/b76ca7850ed1f12257dbdb33716080c04c21dfe7 -->
# fix(executor): clear storage cache for inactive states

Commit: [`b76ca7850e`](https://github.com/jouliene/tycho-vm/commit/b76ca7850ed1f12257dbdb33716080c04c21dfe7)


Problem: After freeze or another inactive-state commit, cached storage
statistics can still describe the prior active state. A transaction can
reach this transition.

Impact: Later storage accounting can use stale cell and bit counts.

Fix: Clear the cache for every inactive committed state and cover freeze
and related transitions. Active-state caching is unchanged.

Compatibility: Storage accounting changes for affected inactive accounts.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

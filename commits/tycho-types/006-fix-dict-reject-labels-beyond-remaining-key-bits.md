<!-- Series position 6 of 8 in tycho-types. Published commit: https://github.com/jouliene/tycho-types/commit/48f7b4dbadea842d2f8cf23f4b4a0de72a022046 -->
# fix(dict): reject labels beyond remaining key bits

Commit: [`48f7b4dbad`](https://github.com/jouliene/tycho-types/commit/48f7b4dbadea842d2f8cf23f4b4a0de72a022046)


Problem: A malformed dictionary edge can claim more label bits than its
remaining key, and a fork can lack a branch bit. An input cell can carry it.

Impact: Dictionary operations can disagree on whether a key exists or
underflow while traversing the same malformed tree.

Fix: Validate edge and fork lengths and pass the remaining key length to
subdictionary parsing. Valid dictionaries keep their results.

Compatibility: Malformed dictionaries now fail during parsing; TVM results
for such cells can change and require a coordinated rollout.

## Verification

- Per-commit build: `cargo check --tests with the sibling tycho-crypto patch; fixture commit also checked with --all-features` — passed on the test server.
- Series tip: `cargo test --all-features (233 unit tests, 9 doctests)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

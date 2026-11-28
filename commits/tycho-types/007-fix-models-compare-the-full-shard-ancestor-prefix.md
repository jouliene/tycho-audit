<!-- Series position 7 of 8 in tycho-types. Published commit: https://github.com/jouliene/tycho-types/commit/e5bc86af44c2d30229e80d7dbd74b18a47206b5f -->
# fix(models): compare the full shard ancestor prefix

Commit: [`e5bc86af44`](https://github.com/jouliene/tycho-types/commit/e5bc86af44c2d30229e80d7dbd74b18a47206b5f)


Problem: The ancestry mask omits part of a non-root shard prefix when it
contains a one bit. A caller can compare siblings or cousins at depth two.

Impact: Shard relationship checks can report false ancestry and choose an
incorrect path for block or state handling.

Fix: Build the mask from the prefix tag and cover deeper shard examples.
Root and depth-one results remain unchanged.

Compatibility: Shard ancestry results change for affected identifiers.

## Verification

- Per-commit build: `cargo check --tests with the sibling tycho-crypto patch; fixture commit also checked with --all-features` — passed on the test server.
- Series tip: `cargo test --all-features (233 unit tests, 9 doctests)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

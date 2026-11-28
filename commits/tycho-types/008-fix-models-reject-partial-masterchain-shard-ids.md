<!-- Series position 8 of 8 in tycho-types. Published commit: https://github.com/jouliene/tycho-types/commit/cf36776dfce813d15908a637d3f7a9a195d9a0f5 -->
# fix(models): reject partial masterchain shard IDs

Commit: [`cf36776dfc`](https://github.com/jouliene/tycho-types/commit/cf36776dfce813d15908a637d3f7a9a195d9a0f5)


Problem: Cell decoding bypasses ShardIdent constructor validation. A peer
can provide a split masterchain shard ID that other constructors reject.

Impact: An invalid block identifier can enter paths that assume the
masterchain shard is never split.

Fix: Route decoded IDs through the validated constructor and return an
invalid-data error for partial masterchain shards.

Compatibility: Decoding of invalid shard IDs now fails.

## Verification

- Per-commit build: `cargo check --tests with the sibling tycho-crypto patch; fixture commit also checked with --all-features` — passed on the test server.
- Series tip: `cargo test --all-features (233 unit tests, 9 doctests)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

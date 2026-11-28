<!-- Series position 12 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/2c13bdea6e6650d22f0d11c8fe324e69d78f53bc -->
# fix(collator): clear every stored queue partition on restart

Commit: [`2c13bdea6e`](https://github.com/jouliene/tycho/commit/2c13bdea6e6650d22f0d11c8fe324e69d78f53bc)

Problem: Restart cleanup removes only the first stored queue partitions. A node with additional partitions can reopen stale queue state.

Impact: Recovered queue data can disagree with the current block history.

Fix: Iterate and clear every persisted partition during restart cleanup. Keep the normal queue path unchanged.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

<!-- Series position 13 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/8974aeec3f009b6c9126e2df06246f0bb6640e25 -->
# fix(collator): require complete queue frontiers

Commit: [`8974aeec3f`](https://github.com/jouliene/tycho/commit/8974aeec3f009b6c9126e2df06246f0bb6640e25)

Problem: A missing shard contribution is treated as an unbounded queue frontier, and the conservative GC path can form an empty range. A block with incomplete frontier data can trigger both paths.

Impact: Collation can advance queue cleanup too far or fail on an empty GC range.

Fix: Require all shard frontiers and skip an empty conservative range. Keep complete-frontier behavior unchanged. The rc3 queue GC regression now waits until compaction finishes before its temporary database is removed.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- The rc3 GC teardown fix is folded into this test-introducing commit.
- Regression test names in the commit diff: `min_processed_to_requires_every_top_and_partition`, `gc_frontier_requires_every_top_contribution`, `test_queue_restore_requires_all_relevant_top_frontiers`.

## Compatibility

Block content changes when a shard lacks a contribution; a coordinated upgrade is required for an existing network.

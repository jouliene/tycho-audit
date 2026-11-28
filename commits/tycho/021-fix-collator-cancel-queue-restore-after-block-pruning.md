<!-- Series position 21 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/c6464cf9efa65bca35a472de99724c97206bc84e -->
# fix(collator): cancel queue restore after block pruning

Commit: [`c6464cf9ef`](https://github.com/jouliene/tycho/commit/c6464cf9efa65bca35a472de99724c97206bc84e)

Problem: A validator restarting after block history pruning can attempt to restore a queue from a block that no longer exists. The old path could continue with an invalid frontier.

Impact: Queue restoration can panic or leave the collator unable to resume after local GC.

Fix: Cancel the invalid restoration, recover from the available frontier, and report the cancellation. Regression tests cover early GC and pruned history.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `queue_restore_after_restart_with_gc_pruned_history`, `queue_restore_tolerates_gc_pruned_predecessor_metadata`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

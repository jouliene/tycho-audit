<!-- Series position 94 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/eadb3b979704f3e425ae29ed14306bac5f95d469 -->
# fix(core): record the actual persistent queue chunk count

Commit: [`eadb3b9797`](https://github.com/jouliene/tycho/commit/eadb3b979704f3e425ae29ed14306bac5f95d469)

Problem: Queue state metadata recorded a planned chunk count even when the writer emitted fewer chunks.

Impact: Restart or state transfer could seek a missing part and fail to restore a valid persistent queue.

Fix: Persist the count of chunks actually written and test the partial-chunk boundary.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression tests: `persistent_queue_state_chunk_boundaries`.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

Existing valid queue state parts remain readable; newly written metadata reflects the actual part count.

<!-- Series position 20 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/cee51ee1c5fe76f6eb3099036719562ab9be19a3 -->
# fix(collator): compare queue bounds in storage order

Commit: [`cee51ee1c5`](https://github.com/jouliene/tycho/commit/cee51ee1c5fe76f6eb3099036719562ab9be19a3)

Problem: A validator can store queue statistics keys whose numeric bounds sort differently from their serialized bytes. Range scans can then omit the tail near the GC frontier.

Impact: A node can miss queue records or fail to restore its stored queue after a block boundary.

Fix: Compare the encoded keys in storage order, name the bounds according to their use, and cover the GC frontier in queue tests.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `statistics_range_bounds_include_masterchain_destination`, `test_gc_removes_masterchain_statistics_at_upper_frontier`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

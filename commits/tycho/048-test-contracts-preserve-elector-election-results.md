<!-- Series position 48 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/3ba9b6ad70c5a824e693c0dd1b997c652b04dfac -->
# test(contracts): preserve elector election results

Commit: [`3ba9b6ad70`](https://github.com/jouliene/tycho/commit/3ba9b6ad70c5a824e693c0dd1b997c652b04dfac)

Problem: Candidate scoring has no independent behavioural oracle.

Impact: A faster selection algorithm could silently change validator order, frozen stakes, weights, or refunds.

Fix: Compare the compiled elector with the original scoring rules across 88 deterministic varied elections.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `matches the old selection, ordering, frozen stakes, and every refund in 88 cases`.

## Compatibility

No separate compatibility claim was recorded in the commit.

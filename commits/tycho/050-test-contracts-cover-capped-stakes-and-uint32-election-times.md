<!-- Series position 50 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/9bdd2183b7662d0cdfea18ca968cde7271dd4f65 -->
# test(contracts): cover capped stakes and uint32 election times

Commit: [`9bdd2183b7`](https://github.com/jouliene/tycho/commit/9bdd2183b7662d0cdfea18ca968cde7271dd4f65)

Problem: Differential election tests omitted stakes above the maximum and timestamps above the signed 32-bit boundary.

Impact: Stake refund or election ordering regressions at these boundaries could go unnoticed.

Fix: Extend the differential cases to capped stakes and unsigned 32-bit election times.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.

## Compatibility

No separate compatibility claim was recorded in the commit.

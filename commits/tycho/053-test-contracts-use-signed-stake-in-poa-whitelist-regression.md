<!-- Series position 53 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/eec61f9b370b8513f000eb8a714ec44cb8c61244 -->
# test(contracts): use signed stake in PoA whitelist regression

Commit: [`eec61f9b37`](https://github.com/jouliene/tycho/commit/eec61f9b370b8513f000eb8a714ec44cb8c61244)

Problem: The PoA whitelist regression used a stake message that did not match the signed production path.

Impact: The test could miss an admission change for real validator stakes.

Fix: Exercise the whitelist case with a signed stake message and retain the closed-list assertion.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.

## Compatibility

No separate compatibility claim was recorded in the commit.

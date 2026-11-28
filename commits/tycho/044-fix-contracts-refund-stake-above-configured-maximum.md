<!-- Series position 44 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/b373ccbbc627b6dc57b1490f1e41d1d71f1fe546 -->
# fix(contracts): refund stake above configured maximum

Commit: [`b373ccbbc6`](https://github.com/jouliene/tycho/commit/b373ccbbc627b6dc57b1490f1e41d1d71f1fe546)

Problem: Election selection capped each participant at maxStake before calculating refunds, discarding the excess.

Impact: A validator staking above maxStake permanently lost the amount above the cap.

Fix: Restore the excluded amount before crediting unused stake to the original wallet.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `credits every coin above the configured maximum stake`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

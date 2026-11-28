<!-- Series position 52 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/eb0078895047e221f13c6abfeba1238fab9a98cd -->
# test(contracts): exercise real config rejection bounce

Commit: [`eb00788950`](https://github.com/jouliene/tycho/commit/eb0078895047e221f13c6abfeba1238fab9a98cd)

Problem: Election recovery was tested with a synthetic bounce rather than a rejection from the Config contract.

Impact: A mismatch between the two contracts could leave stake frozen after a rejected validator set.

Fix: Drive the rejection through the Config contract and assert the elector's bounce recovery path.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `recovers only once from a real config rejection bounce`.

## Compatibility

No separate compatibility claim was recorded in the commit.

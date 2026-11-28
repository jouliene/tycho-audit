<!-- Series position 37 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/10ba390a29dbef07dead5d0abf36fdee34ca0a90 -->
# fix(contracts): protect voting configuration from invalid updates

Commit: [`10ba390a29`](https://github.com/jouliene/tycho/commit/10ba390a29dbef07dead5d0abf36fdee34ca0a90)

Problem: Param 11 could be removed, malformed, or weakened through an ordinary proposal or master write.

Impact: Governance could become unable to parse its own rules or win future proposals.

Fix: Require a present, structurally valid and winnable voting setup on both write paths and classify param 11 as critical regardless of the configurable list.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects malformed or unwinnable parameter 11 master updates`, `accepts a valid parameter 11 master update`, `requires critical voting to change parameter 11 even when omitted from the critical list`, `cannot delete parameter 11 through an accepted proposal`, `cannot install unwinnable parameter 11 through an accepted proposal`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

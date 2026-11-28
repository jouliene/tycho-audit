<!-- Series position 31 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/2169ba8ebcd700b69a7de833b686e71efc3d4334 -->
# fix(contracts): allow removal proposals with null values

Commit: [`2169ba8ebc`](https://github.com/jouliene/tycho/commit/2169ba8ebcd700b69a7de833b686e71efc3d4334)

Problem: Proposal pricing calls CDATASIZE on a null value, aborting every removal proposal.

Impact: Governance cannot remove a non-mandatory configuration parameter.

Fix: Treat a null value as zero content bits and refs when pricing storage; cover creation in the governance harness.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `creates a proposal to remove a non-mandatory config parameter`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

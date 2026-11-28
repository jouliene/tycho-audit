<!-- Series position 29 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/b310bd2478f512b2df2d50ff076d74768fc38432 -->
# fix(config): bind governance proposals to validator rounds

Commit: [`b310bd2478`](https://github.com/jouliene/tycho/commit/b310bd2478f512b2df2d50ff076d74768fc38432)

Problem: A validator or proposer can reuse votes across validator rounds, submit normal proposals for privileged actions, or create malformed proposal tuples that cannot be read consistently.

Impact: Governance may count stale votes, bypass the intended critical-action delay, or stall a proposal.

Fix: Reset per-round voters, bind votes to the validator set, enforce critical classification, preserve getter lists, and align proposal serialization and replies. The shared regression harness exercises these connected paths.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `starts a new validator-set round with an empty per-round voter set`, `rejects an exact prior-round signed vote after a correct round reset`, `reports proposal voters and the proposal list through getters`, `applies a critical master-key proposal only after four winning vset rounds`.

## Compatibility

Governance vote and proposal encoding changes; existing in-flight proposals need a coordinated transition.

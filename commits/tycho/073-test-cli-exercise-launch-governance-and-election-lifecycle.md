<!-- Series position 73 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/e038d4dbf6113b0138d27563d3f8cec270cf3a66 -->
# test(cli): exercise launch governance and election lifecycle

Commit: [`e038d4dbf6`](https://github.com/jouliene/tycho/commit/e038d4dbf6113b0138d27563d3f8cec270cf3a66)

Problem: Embedded contract signatures and message payloads were only checked in isolated builders, leaving the launch path untested end to end.

Impact: A CLI or contract encoding mismatch could make genesis governance or election rotation unusable.

Fix: Run the launch configuration through the executor and exercise master, proposal, vote, stake and election transitions against the embedded contracts.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `generated_launch_zerostate_runs_governance_and_election_round`.

## Compatibility

No separate compatibility claim was recorded in the commit.

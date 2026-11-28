<!-- Series position 40 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/93a340ea83a78adf92e0d6dd7ff1fc01623a1dc2 -->
# fix(contracts): bind votes to proposal instances and expiry

Commit: [`93a340ea83`](https://github.com/jouliene/tycho/commit/93a340ea83a78adf92e0d6dd7ff1fc01623a1dc2)

Problem: A signed validator vote could be replayed when identical proposal content was re-created in the same validator set.

Impact: Accepted special proposals could be pushed through again with old signatures when governance thresholds permit.

Fix: Store the proposal creation logical time as an instance ID and include it and expiry in the signed vote domain; update the TypeScript wrapper and regression tests.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects a replayed special-proposal vote on a new same-set instance`, `invalidates old signatures when a proposal expiry is extended`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

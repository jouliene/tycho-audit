<!-- Series position 38 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/40d8278f5f03eeabe0c6f87d4090774d4ee8c14a -->
# fix(contracts): remove external validator voting

Commit: [`40d8278f5f`](https://github.com/jouliene/tycho/commit/40d8278f5f03eeabe0c6f87d4090774d4ee8c14a)

Problem: External validator votes shared the master seqno and could be accepted before a proposal or new vote was established.

Impact: A validator could submit free accepted transactions and invalidate pending master actions.

Fix: Reject external vote operations before acceptance; validators continue to vote through the internal relay path.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects external validator votes without consuming the master seqno`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

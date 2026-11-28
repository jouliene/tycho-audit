<!-- Series position 34 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/ab4acfc9e32dc84692d7230a913238a717d24cc3 -->
# test(contracts): measure config tick gas at large sets

Commit: [`ab4acfc9e3`](https://github.com/jouliene/tycho/commit/ab4acfc9e32dc84692d7230a913238a717d24cc3)

Problem: Config tick gas at large validator and proposal counts was not pinned by tests.

Impact: A governance update could exceed the special gas budget without a regression signal.

Fix: Measure rotation at 1000 validators and synchronization with 1000 stored proposals in the sandbox.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rotates a 1000-validator set within special gas limits`, `syncs one proposal in a 1000-proposal dictionary`.

## Compatibility

No separate compatibility claim was recorded in the commit.

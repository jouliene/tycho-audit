<!-- Series position 33 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/59c8a71b93b5ef4034c018c2c9f155f958547e8c -->
# fix(contracts): acknowledge zero-price proposals

Commit: [`59c8a71b93`](https://github.com/jouliene/tycho/commit/59c8a71b93b5ef4034c018c2c9f155f958547e8c)

Problem: A successful proposal priced at zero is treated as a rejection when choosing the reply tag.

Impact: Proposers receive status zero even though their proposal is stored.

Fix: Classify every nonnegative price as success and cover zero-price voting configuration.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `acknowledges a proposal when configured storage prices are zero`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

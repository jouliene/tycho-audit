<!-- Series position 58 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/e70fd89fc77b2609c49563d42e6cecfb7ebbee74 -->
# fix(config): preserve gas for master actions

Commit: [`e70fd89fc7`](https://github.com/jouliene/tycho/commit/e70fd89fc77b2609c49563d42e6cecfb7ebbee74)

Problem: Governance or the master key could lower masterchain special gas below the cost of another master action.

Impact: A low gas limit could make the config master key unable to repair the network.

Fix: Require a one-million-unit special gas floor for parameter 20 at proposal creation, proposal execution, and master writes.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects masterchain gas limits that strand the master path`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

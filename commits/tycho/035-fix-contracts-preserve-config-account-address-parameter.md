<!-- Series position 35 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/fd0c881995f841ff0cb18b4e680b21b6b27d1dcb -->
# fix(contracts): preserve config account address parameter

Commit: [`fd0c881995`](https://github.com/jouliene/tycho/commit/fd0c881995f841ff0cb18b4e680b21b6b27d1dcb)

Problem: Master actions and accepted proposals can replace config parameter 0 with a different address.

Impact: The node rejects the resulting configuration and collation can stop.

Fix: Require the exact masterchain address of the executing config contract on both update paths, with regressions for each.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects a master action that points config parameter zero elsewhere`, `does not execute a proposal that points config parameter zero elsewhere`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

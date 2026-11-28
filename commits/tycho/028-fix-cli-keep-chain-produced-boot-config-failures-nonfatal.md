<!-- Series position 28 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/229981c7c9544094473c49d6d85dead31a7f66a1 -->
# fix(cli): keep chain-produced boot config failures nonfatal

Commit: [`229981c7c9`](https://github.com/jouliene/tycho/commit/229981c7c9544094473c49d6d85dead31a7f66a1)

Problem: A valid peer chain can contain config data that the local node refuses at admission after upgrade or during boot.

Impact: Treating that state as a fatal startup error prevents the node from retrying or reporting the rejected chain condition.

Fix: Handle chain-produced admission failures as recoverable boot errors while retaining strict checks for operator-provided genesis configuration.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `invalid_zerostate_stops_boot_but_later_state_does_not`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

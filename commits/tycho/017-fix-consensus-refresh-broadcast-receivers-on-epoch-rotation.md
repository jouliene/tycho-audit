<!-- Series position 17 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/cd549326379fe00b8dc76303431ab158ee3d8dfd -->
# fix(consensus): refresh broadcast receivers on epoch rotation

Commit: [`cd54932637`](https://github.com/jouliene/tycho/commit/cd549326379fe00b8dc76303431ab158ee3d8dfd)

Problem: The receiver schedule retains previous-epoch peers after a validator-set change. A node rotating epochs can send to stale recipients.

Impact: Broadcast traffic leaks to former validators and wastes bandwidth for an entire epoch.

Fix: Recompute receivers when the epoch rotates. Keep the current-epoch schedule and block content unchanged.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `rotation_removes_previous_only_broadcast_receivers`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

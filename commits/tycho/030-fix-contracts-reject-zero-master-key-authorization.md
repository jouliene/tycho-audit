<!-- Series position 30 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/dfae585bb72ce86c3c5172c238e3316b61743c3b -->
# fix(contracts): reject zero master key authorization

Commit: [`dfae585bb7`](https://github.com/jouliene/tycho/commit/dfae585bb72ce86c3c5172c238e3316b61743c3b)

Problem: A removed master key is stored as zero, which the legacy VM can authenticate with a forged Ed25519 signature.

Impact: Anyone can execute master actions after the key is cleared.

Fix: Reject zero before the master signature check and cover the forged external action.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects forged master actions when the stored public key is zero`.

## Compatibility

A zero master key no longer authorizes actions.

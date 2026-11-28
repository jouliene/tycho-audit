<!-- Series position 69 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/511c9fcbaa126e30a12620362c262e7d198085c0 -->
# fix(cli): require governance voting setup at genesis

Commit: [`511c9fcbaa`](https://github.com/jouliene/tycho/commit/511c9fcbaa126e30a12620362c262e7d198085c0)

Problem: Genesis config param 9 did not require voting setup param 11.

Impact: A later malformed configuration could omit the rules needed for governance liveness.

Fix: Add param 11 to the mandatory list and pin that default in Rust.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

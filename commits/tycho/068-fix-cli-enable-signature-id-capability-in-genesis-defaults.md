<!-- Series position 68 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/3d2403aabff769f3761c15f69f4452e27763542f -->
# fix(cli): enable signature-id capability in genesis defaults

Commit: [`3d2403aabf`](https://github.com/jouliene/tycho/commit/3d2403aabff769f3761c15f69f4452e27763542f)

Problem: The default zerostate capabilities omit CapSignatureWithId despite the launch signing policy.

Impact: Generated networks would validate signatures without the network ID domain.

Fix: Include CapSignatureWithId in config param 8 and assert the default in Rust.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

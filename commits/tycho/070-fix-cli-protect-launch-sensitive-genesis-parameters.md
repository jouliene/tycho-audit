<!-- Series position 70 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/003bca862e36936ce21d67b23e340454ef0360de -->
# fix(cli): protect launch-sensitive genesis parameters

Commit: [`003bca862e`](https://github.com/jouliene/tycho/commit/003bca862e36936ce21d67b23e340454ef0360de)

Problem: The default critical list omits capability, governance, gas, consensus and slasher settings required by the contract rules.

Impact: A normal proposal could change launch-sensitive parameters without the critical voting rounds.

Fix: Apply the K1b recommended critical list for ordinary elections and assert each newly protected parameter.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

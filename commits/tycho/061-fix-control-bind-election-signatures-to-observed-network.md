<!-- Series position 61 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/7c523f86d420e25bad276ce8ae42b2a69825544f -->
# fix(control): bind election signatures to observed network

Commit: [`7c523f86d4`](https://github.com/jouliene/tycho/commit/7c523f86d420e25bad276ce8ae42b2a69825544f)

Problem: The control endpoint trusted the requested network ID and capabilities when signing validator election payloads.

Impact: A mismatched signing context could produce signatures outside the active network domain.

Fix: Validate both fields against the current parsed blockchain config before signing, and exercise matching and mismatched requests.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `election_signing_context_must_match_observed_network`.

## Compatibility

Election signatures use the active network domain.

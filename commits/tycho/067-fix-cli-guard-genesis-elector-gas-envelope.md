<!-- Series position 67 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/1c6df135f088aa630c37ecc416fe9d237a8c08db -->
# fix(cli): guard genesis elector gas envelope

Commit: [`1c6df135f0`](https://github.com/jouliene/tycho/commit/1c6df135f088aa630c37ecc416fe9d237a8c08db)

Problem: A genesis config can allow more election participants than the elector can process within the special gas limit.

Impact: Validator-set rotation can stall when a sufficiently large election runs out of gas.

Fix: Reject unsafe validator counts and gas settings while preserving the measured 400-validator envelope; cover both bounds in genesis tests.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `genesis_rejects_elector_gas_envelope_overrun`.

## Compatibility

Genesis configurations above the measured election envelope are rejected.

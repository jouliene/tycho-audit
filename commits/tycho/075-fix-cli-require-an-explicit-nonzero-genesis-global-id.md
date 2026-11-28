<!-- Series position 75 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/a7b22d0b4d5c9d27deb3877305c3e39c12a20a47 -->
# fix(cli): require an explicit nonzero genesis global id

Commit: [`a7b22d0b4d`](https://github.com/jouliene/tycho/commit/a7b22d0b4d5c9d27deb3877305c3e39c12a20a47)

Problem: The generated template used zero as the signature replay domain.

Impact: Networks made from the default could accept signatures created for another network using the same keys.

Fix: Require the operator to replace a template placeholder and reject zero or missing global IDs before writing a zerostate.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `zerostate_generation_rejects_zero_or_missing_global_id`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

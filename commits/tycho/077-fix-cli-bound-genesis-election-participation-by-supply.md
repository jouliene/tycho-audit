<!-- Series position 77 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/337e7d59a80cf3248f8b0c4c5d3a47d711ca06b7 -->
# fix(cli): bound genesis election participation by supply

Commit: [`337e7d59a8`](https://github.com/jouliene/tycho/commit/337e7d59a80cf3248f8b0c4c5d3a47d711ca06b7)

Problem: The generator did not relate the configured minimum stake to the number of participants funded by the initial supply.

Impact: A launch could exceed the measured 1095-participant elector gas envelope.

Fix: Refuse excess initial capacity and print the supply, minimum stake, and resulting participant maximum with generated hashes.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `genesis_capacity_checks_supply_against_minimum_stake`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

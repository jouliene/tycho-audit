<!-- Series position 82 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/ea3fc64ba8e98e5ca8dfae4f3b87490634a0d53a -->
# test(cli): measure the embedded elector at the launch gas bound

Commit: [`ea3fc64ba8`](https://github.com/jouliene/tycho/commit/ea3fc64ba8e98e5ca8dfae4f3b87490634a0d53a)

Problem: The 400-validator, 1095-participant gas envelope had only been measured in the TypeScript emulator.

Impact: Executor differences could invalidate the launch budget at the recommended bound.

Fix: Construct the matching dispersed election state, execute the embedded elector tick with production executor parameters, and assert one successful message within half the 100M special gas limit. The measured real-executor gas is 47,550,512; the emulator reports 47,550,637.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `embedded_elector_election_fits_half_production_special_gas`.

## Compatibility

No separate compatibility claim was recorded in the commit.

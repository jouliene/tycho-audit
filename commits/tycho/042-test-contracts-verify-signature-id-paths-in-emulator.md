<!-- Series position 42 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/29ba2c2a365551064544ace11d4a45356af75ae9 -->
# test(contracts): verify signature-id paths in emulator

Commit: [`29ba2c2a36`](https://github.com/jouliene/tycho/commit/29ba2c2a365551064544ace11d4a45356af75ae9)

Problem: Launch enables CapSignatureWithId, but config and slasher signature paths were tested only without it.

Impact: A signer or contract mismatch could break governance voting, master actions, or slasher batches at launch.

Fix: Enable the capability in emulator config and verify legacy signatures fail while network-id signatures succeed on all three paths.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `requires the network signature id for master messages when enabled`, `requires the network signature id for internal votes when enabled`, `requires the network signature id for batches when enabled`.

## Compatibility

No separate compatibility claim was recorded in the commit.

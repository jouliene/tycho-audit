<!-- Series position 16 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/37ad7f30ca2d2ae4e021db61b2da176adb3b5c57 -->
# test(collator): cover invalid masterchain message outputs

Commit: [`37ad7f30ca`](https://github.com/jouliene/tycho/commit/37ad7f30ca2d2ae4e021db61b2da176adb3b5c57)

Problem: A contract can attempt to emit a variable-address destination from a masterchain transaction. A test at the executor boundary alone does not show whether collation admits the resulting message.

Impact: An admitted invalid output could enter a block and fail later validation or application.

Fix: Exercise the transaction through collation and assert the invalid output does not enter the block; extend the external-library admission case.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `masterchain_variable_outputs_do_not_enter_collation`.

## Compatibility

No separate compatibility claim was recorded in the commit.

Requires: tycho-vm "fix(executor): reject unrewritable destination addresses"

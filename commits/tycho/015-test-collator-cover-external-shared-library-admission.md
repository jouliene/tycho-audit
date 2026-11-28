<!-- Series position 15 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/d7dc2b5445905b9c6b9c0100abca7b6e8fb178fc -->
# test(collator): cover external shared-library admission

Commit: [`d7dc2b5445`](https://github.com/jouliene/tycho/commit/d7dc2b5445905b9c6b9c0100abca7b6e8fb178fc)

Problem: A shared-subtree library dictionary can enter through an external StateInit for a funded uninitialized masterchain account.

Impact: Without bounded executor validation, this message can stall collation before VM execution.

Fix: Drive the external message through MessagesExecutor and assert it is skipped at multiple dictionary depths.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `masterchain_external_shared_libraries_are_skipped`.

## Compatibility

No separate compatibility claim was recorded in the commit.

Requires: tycho-vm "fix(executor): bound public library validation"

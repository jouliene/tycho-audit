<!-- Series position 78 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/9b94bf4fc03666d09430644a1215a8916516a73f -->
# fix(cli): write secret keys with owner-only permissions

Commit: [`9b94bf4fc0`](https://github.com/jouliene/tycho/commit/9b94bf4fc03666d09430644a1215a8916516a73f)

Problem: Node and election key files inherited the process umask, and key arguments had no exposure warning.

Impact: Generated secrets could be readable by other local users or exposed through process arguments and shell history.

Fix: Create or rewrite secret JSON files at mode 0600 and warn at every CLI secret-key argument path.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `generated_secret_key_files_are_owner_only`.

## Compatibility

No separate compatibility claim was recorded in the commit.

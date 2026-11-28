<!-- Series position 80 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/8d44a8a08674c1211d5d902f8caa24f834bbe8d3 -->
# fix(cli): require an explicit choice for unverified system code

Commit: [`8d44a8a086`](https://github.com/jouliene/tycho/commit/8d44a8a08674c1211d5d902f8caa24f834bbe8d3)

Problem: Genesis accepted arbitrary Config and Elector code overrides without distinguishing them from the embedded verified binaries.

Impact: An operator could unknowingly launch with unreviewed system contract code.

Fix: Compare override roots with the embedded binaries and require --i-know-what-i-am-doing for a different root, with a visible warning. Cover both override paths in a focused unit test.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `code_overrides_require_an_explicit_unaudited_choice`.

## Compatibility

No separate compatibility claim was recorded in the commit.

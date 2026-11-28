<!-- Series position 90 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/f08d9c2aa2c59c32aa34a9c721c8bc962f570d56 -->
# style: format touched Rust code with nightly rustfmt

Commit: [`f08d9c2aa2`](https://github.com/jouliene/tycho/commit/f08d9c2aa2c59c32aa34a9c721c8bc962f570d56)

Problem: Rebased fixes retained formatting from different points of the working history, leaving touched Rust files inconsistent with the repository formatter.

Impact: Formatting checks and later reviews show unrelated line noise.

Fix: Apply the pinned nightly rustfmt to the touched files and retain the formatting changes from the frozen line.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `elector_data`.

## Compatibility

No separate compatibility claim was recorded in the commit.

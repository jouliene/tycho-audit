<!-- Series position 92 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/959c05b4715f8d5f24922476ea0d7f6032e74ede -->
# fix(lint): clear diagnostics across touched crates

Commit: [`959c05b471`](https://github.com/jouliene/tycho/commit/959c05b4715f8d5f24922476ea0d7f6032e74ede)

Problem: The integrated source line retains compiler and lint diagnostics in touched crates, masking new warnings.

Impact: Workspace lint checks can fail or become less useful for later fixes.

Fix: Refine the touched Rust code and lint target while preserving runtime behavior; verify all affected crates with test compilation.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

No separate compatibility claim was recorded in the commit.

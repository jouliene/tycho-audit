<!-- Series position 91 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/f6297e466fe3f12f045f3fe7c222c9d2277c10d4 -->
# fix(lint): scope workspace features and utility diagnostics

Commit: [`f6297e466f`](https://github.com/jouliene/tycho/commit/f6297e466fe3f12f045f3fe7c222c9d2277c10d4)

Problem: Utility code and the workspace lint target produce diagnostics on the integrated source line.

Impact: Lint runs obscure actionable warnings and can fail the configured gate.

Fix: Scope feature selection in the justfile and simplify utility writer and serialization code without changing their behavior.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

No separate compatibility claim was recorded in the commit.

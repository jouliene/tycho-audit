<!-- Series position 87 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/dc4f4882671580c1759fec5c50b6f6e7a3d334f6 -->
# build(collator): lock assembler test dependencies

Commit: [`dc4f488267`](https://github.com/jouliene/tycho/commit/dc4f4882671580c1759fec5c50b6f6e7a3d334f6)

Problem: Collator regression tests use tycho-asm macros that were missing from the committed lockfile.

Impact: Locked test builds cannot resolve the test-only assembler dependency graph.

Fix: Lock the assembler, parser and supporting crates required by collator tests without changing runtime dependencies.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

No separate compatibility claim was recorded in the commit.

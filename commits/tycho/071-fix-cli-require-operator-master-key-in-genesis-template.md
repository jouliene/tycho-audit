<!-- Series position 71 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/0e55e1a5070316a7a8e967d286c3b3ee3242da55 -->
# fix(cli): require operator master key in genesis template

Commit: [`0e55e1a507`](https://github.com/jouliene/tycho/commit/0e55e1a5070316a7a8e967d286c3b3ee3242da55)

Problem: The generated template presents a null config master key even though launch requires one.

Impact: Operators can overlook the missing authority until generation fails.

Fix: Emit an explicit required-key placeholder; generation continues to reject missing or weak keys, and a test verifies valid replacement.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `genesis_template_requires_an_operator_master_key`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

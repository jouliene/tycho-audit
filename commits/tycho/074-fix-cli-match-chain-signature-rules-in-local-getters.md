<!-- Series position 74 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/415d81d52ba5eb552e5a2cc3578679c67633b068 -->
# fix(cli): match chain signature rules in local getters

Commit: [`415d81d52b`](https://github.com/jouliene/tycho/commit/415d81d52ba5eb552e5a2cc3578679c67633b068)

Problem: Local get-method emulation left the VM small-order key rule disabled.

Impact: Operator getters could disagree with on-chain execution.

Fix: Enable the node signature-key behaviour modifier for local getters.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

No separate compatibility claim was recorded in the commit.

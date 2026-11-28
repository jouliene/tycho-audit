<!-- Series position 106 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/058a31570b151b5845541c4145e18503fa32657d -->
# build(deps): replace yanked chacha20 lock entry

Commit: [`058a31570b`](https://github.com/jouliene/tycho/commit/058a31570b151b5845541c4145e18503fa32657d)

Problem: The locked chacha20 0.10.0 release was yanked. The registry warning does not identify an affected API or a demonstrated defect.

Impact: The node's QUIC dependency graph retains a yanked cryptography package and emits an audit warning.

Fix: Update chacha20 to 0.10.2 in Cargo.lock without source changes.

Registry context: chacha20 0.10.0 was yanked without an identified defect or affected API in the audit report. This is a lock-only maintenance update.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression coverage: Lock-only change; no new source regression test.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

No application protocol or API change; dependency implementation versions change.

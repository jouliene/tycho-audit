<!-- Series position 104 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/c4553b9a580b2f96d09dcbe364ee4f7f8056234a -->
# build(deps): update webpki dependency family

Commit: [`c4553b9a58`](https://github.com/jouliene/tycho/commit/c4553b9a580b2f96d09dcbe364ee4f7f8056234a)

Problem: The locked webpki dependency family has a published security update.

Impact: Outbound HTTPS trust decisions use the locked root package.

Fix: Update webpki-roots to 1.0.10 and its required lock entries. No source code changes are included.

Advisory context: RUSTSEC-2026-0381 affects the outbound HTTPS root store used for configured S3 and CLI services. QUIC uses raw-key verification instead of these roots.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression coverage: Lock-only change; no new source regression test.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

No application protocol or API change; dependency implementation versions change.

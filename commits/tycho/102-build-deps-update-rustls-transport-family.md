<!-- Series position 102 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/ee6e9758d287e01fc2341a56fd0eef6e1ccea7e8 -->
# build(deps): update rustls transport family

Commit: [`ee6e9758d2`](https://github.com/jouliene/tycho/commit/ee6e9758d287e01fc2341a56fd0eef6e1ccea7e8)

Problem: The locked rustls transport family contains published security advisories in TLS handling.

Impact: Unauthenticated peers reach QUIC TLS parsing, and outbound HTTPS also relies on this boundary.

Fix: Update rustls to 0.23.46, rustls-webpki to 0.103.17, and their required aws-lc entries in Cargo.lock.

Advisory context: RUSTSEC-2026-0285, 0346, 0348, 0349, and 0382. The TLS-record issue and web-PKI trust paths concern outbound HTTPS; QUIC uses TLS CRYPTO frames and raw-key verification. Brotli decompression and custom session-store debug logging are not enabled.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression coverage: Lock-only change; no new source regression test.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

No application protocol or API change; TLS implementation versions change.

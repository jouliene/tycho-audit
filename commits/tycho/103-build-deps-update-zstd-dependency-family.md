<!-- Series position 103 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/a09e096a58799e2757d3c5b4775496f93c0c2ea4 -->
# build(deps): update zstd dependency family

Commit: [`a09e096a58`](https://github.com/jouliene/tycho/commit/a09e096a58799e2757d3c5b4775496f93c0c2ea4)

Problem: The locked zstd dependency family has a published security update.

Impact: Peer-controlled compressed blocks and downloads reach the decompression boundary.

Fix: Update zstd-safe to 7.4.0 and its required lock entries. No source code changes are included.

Advisory context: RUSTSEC-2026-0395–0406 and 0410. Peer-controlled compressed downloads reach the compression wrapper; several advisory-specific APIs (seekable frames, dictionary training, and experimental context cloning) are not used.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression coverage: Lock-only change; no new source regression test.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

No application protocol or API change; dependency implementation versions change.

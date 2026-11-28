<!-- Series position 105 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/d3385231e19081bb2ab9e9847369069e0f7b184d -->
# build(deps): update tokio dependency family

Commit: [`d3385231e1`](https://github.com/jouliene/tycho/commit/d3385231e19081bb2ab9e9847369069e0f7b184d)

Problem: The locked tokio dependency family has a published security update.

Impact: Runtime tasks, timers, and network I/O use the affected dependency.

Fix: Update tokio to 1.53.3 and its required lock entries. No source code changes are included.

Advisory context: RUSTSEC-2026-0386. The update is lock-only and stays within the existing compatible Tokio range.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression coverage: Lock-only change; no new source regression test.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

No application protocol or API change; dependency implementation versions change.

<!-- Series position 98 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/cf01d8704f5faa2db7ebcf6d803a2fc31843310e -->
# fix(consensus): handle forgotten dependency epochs without panic

Commit: [`cf01d8704f`](https://github.com/jouliene/tycho/commit/cf01d8704f5faa2db7ebcf6d803a2fc31843310e)

Problem: A dependency can outlive the validator-set epoch needed to count its download peers.

Impact: A stale dependency could panic the downloader and interrupt consensus work.

Fix: Return a not-found result when that epoch has been forgotten and test the stale-epoch path.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression tests: `forgotten_epoch_does_not_panic_download`.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

No protocol or storage format change.

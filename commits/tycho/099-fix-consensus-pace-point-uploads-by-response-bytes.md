<!-- Series position 99 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/5aa52610a332aeaf5d808e0696e67ab53ecbd3f3 -->
# fix(consensus): pace point uploads by response bytes

Commit: [`5aa52610a3`](https://github.com/jouliene/tycho/commit/5aa52610a332aeaf5d808e0696e67ab53ecbd3f3)

Problem: A peer can request large points faster than a request-count limit accounts for outgoing bytes.

Impact: A validator can monopolize upload bandwidth and delay consensus traffic.

Fix: Charge actual response bytes against a configured per-peer upload rate and return TryLater when the budget is exhausted. Cover byte charging in tests.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression tests: `repeated_large_uploads_are_paced_by_bytes`.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

The response format is unchanged; rate-limited peers receive TryLater.

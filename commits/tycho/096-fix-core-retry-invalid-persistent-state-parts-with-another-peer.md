<!-- Series position 96 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/4d1a580e8abad3d701014a9c0956e4d7d8c8610e -->
# fix(core): retry invalid persistent state parts with another peer

Commit: [`4d1a580e8a`](https://github.com/jouliene/tycho/commit/4d1a580e8abad3d701014a9c0956e4d7d8c8610e)

Problem: Cold boot accepted a peer's state part before validation and could fail the whole restore on a bad part. The initial retry path bypassed weighted peer selection.

Impact: One faulty or malicious peer could prevent a node from joining despite other healthy peers.

Fix: Validate each part, retry a bad part from another peer, and retain weighted peer selection from the first request. Cover bad-part and retry behavior.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression tests: `invalid_queue_state_retries_with_peer_penalty`, `persistent_state_retry_prefers_another_peer`.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

The state wire format and stored format are unchanged.

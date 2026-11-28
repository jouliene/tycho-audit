<!-- Series position 93 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/77bfe91341c09bcbcfb0a715a323e6025934e542 -->
# fix(network): bound incomplete request frames per connection

Commit: [`77bfe91341`](https://github.com/jouliene/tycho/commit/77bfe91341c09bcbcfb0a715a323e6025934e542)

Problem: A connected peer can advertise a large request length and leave the frame incomplete, retaining receive memory while more fragments arrive.

Impact: Repeated incomplete frames can exhaust node memory and interrupt P2P service.

Fix: Parse request framing incrementally, enforce the configured frame bound before buffering payload bytes, and cover fragmented, oversized, and normal requests. The admission-limit and global-budget experiments are excluded.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression tests: `incomplete_body_does_not_reserve_advertised_size`, `large_request_and_response_round_trip_with_existing_wire_header`, `request_frame_limit_and_body_round_trip`.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

Valid request wire frames remain unchanged; oversized frames are rejected earlier.

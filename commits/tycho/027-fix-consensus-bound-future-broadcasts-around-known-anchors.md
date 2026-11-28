<!-- Series position 27 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/8b9b5fcd54ed96038940dab45fc5e5d36fec66ba -->
# fix(consensus): bound future broadcasts around known anchors

Commit: [`8b9b5fcd54`](https://github.com/jouliene/tycho/commit/8b9b5fcd54ed96038940dab45fc5e5d36fec66ba)

Problem: A signed broadcast for a far-future round allocated a pre-sized map that DAG progress did not evict. A narrow cutoff also rejected legal broadcasts when the receiving node lagged its peers.

Impact: A validator could grow peer memory and flush work; rejecting legal catch-up traffic could disconnect the validators needed for rejoin.

Fix: Bound cached rounds around the authenticated anchor, local head, and configured maximum lag. Allocate round shards lazily, evict stale entries, and debounce out-of-window reports without peer bans. Cover bounded growth and legal lag in tests.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression tests: `cache_keeps_a_verified_round_beyond_the_local_history_window`, `signed_far_future_broadcasts_do_not_allocate_rounds`.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

The peer wire format is unchanged. Far-future broadcasts outside the legal window are dropped.

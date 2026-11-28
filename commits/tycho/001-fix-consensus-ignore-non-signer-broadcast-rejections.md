<!-- Series position 1 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/aa0423c7fc818f53c2551911c2992de3fbe90076 -->
# fix(consensus): ignore non-signer broadcast rejections

Commit: [`aa0423c7fc`](https://github.com/jouliene/tycho/commit/aa0423c7fc818f53c2551911c2992de3fbe90076)

Problem: A scheduled broadcast receiver that is not a block signer can reject an offer. The broadcaster treats that response as a failed block broadcast even though the signer quorum has accepted it.

Impact: The collector can wait on an irrelevant rejection and delay or stall a round under the scheduled peer layout.

Fix: Distinguish signer responses from other scheduled recipients and ignore non-signer rejection for broadcast success. Keep signer checks.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `broadcaster_error_advances_collector_round_without_dag_threshold`, `broadcaster_ok_does_not_advance_without_dag_threshold`, `broadcast_tl_error_counts_only_current_signers`, `scheduled_resolved_peer_is_broadcast_receiver_before_signer_epoch`.

## Compatibility

Broadcast scheduling is unchanged; round completion can advance where a non-signer rejects.

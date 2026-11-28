<!-- Series position 10 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/f35d595138d69dd00fbc870984c9e773aba3d9b3 -->
# fix(core): keep cold-boot discovery alive after peer failures

Commit: [`f35d595138`](https://github.com/jouliene/tycho/commit/f35d595138d69dd00fbc870984c9e773aba3d9b3)

Problem: Cold boot can stop discovering key blocks after a failed peer request or accept an inconsistent batch of key IDs. A peer can withhold or return malformed responses during the search.

Impact: A fresh node can remain unable to join the chain and may blame an honest proof peer for a local ID-linkage failure.

Fix: Validate offered ID batches, continue discovery across peer failures, and classify linkage errors without penalizing the proof source. Keep the same trusted anchor requirement.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `key_block_retry_delay_remains_bounded_after_transient_failures`, `proof_server_is_not_blamed_for_context_dependent_linkage_failure`, `check_next_proof`, `cold_boot_recovers_persisted_non_key_init_block`, `cold_boot_rejects_oversized_key_id_response`, `cold_boot_keeps_retrying_repeated_unavailable_proof`, `masterchain_proof_uses_key_epoch_of_key_and_non_key_predecessors`, `make_loopback_rpc_with_ids`.

## Compatibility

Malformed key-ID batches are refused; valid sync data is unchanged.

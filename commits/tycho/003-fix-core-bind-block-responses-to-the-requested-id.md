<!-- Series position 3 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/45e9bfcb47d3f652dc7e6fa4471e19446e22fbfe -->
# fix(core): bind block responses to the requested id

Commit: [`45e9bfcb47`](https://github.com/jouliene/tycho/commit/45e9bfcb47d3f652dc7e6fa4471e19446e22fbfe)

Problem: A live get_block response is accepted if its block is internally consistent, even when it is not the shard block requested by the node. A peer can substitute another block and its shard proof.

Impact: The node can follow the wrong block during live synchronization.

Fix: Compare the returned block identifier with the requested one before accepting the proof. Other proof checks remain unchanged.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `live_get_block_exact_id_positive_control_persists_only_requested_fixture`, `live_get_block_rejects_valid_substituted_id_before_persistence`.

## Compatibility

Peers returning a different block now receive a rejection.

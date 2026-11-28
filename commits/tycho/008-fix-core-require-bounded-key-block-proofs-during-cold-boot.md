<!-- Series position 8 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/5bcea645c830ecf25b7fd476087f45c896349ffd -->
# fix(core): require bounded key-block proofs during cold boot

Commit: [`5bcea645c8`](https://github.com/jouliene/tycho/commit/5bcea645c830ecf25b7fd476087f45c896349ffd)

Problem: Cold boot can treat a non-key block as the next key block and can retry an invalid key-block proof without a useful bound. A peer can offer these responses.

Impact: The node can persist an invalid init ID or remain stuck at boot.

Fix: Require the key-block proof and bound retries before accepting the candidate. Continue discovery after a rejected response.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `cold_boot_rejects_non_key_block_in_key_id_response`, `cold_boot_retries_key_ids_after_unavailable_proof`, `cold_boot_stops_retrying_repeated_unavailable_proof`, `make_proof`.

## Compatibility

Invalid key-block offers are rejected; proof format is unchanged.

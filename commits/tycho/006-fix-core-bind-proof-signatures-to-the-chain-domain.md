<!-- Series position 6 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/3e15771da44d1798b07f876bef73f515d1f1920f -->
# fix(core): bind proof signatures to the chain domain

Commit: [`3e15771da4`](https://github.com/jouliene/tycho/commit/3e15771da44d1798b07f876bef73f515d1f1920f)

Problem: Proof verification can accept signatures from another network if the networks reuse enough validator keys. A peer can offer that proof during cold boot.

Impact: The node can admit a foreign-chain proof as local chain history.

Fix: Bind proof verification to the expected chain domain and exercise cold-boot rejection through the production client path.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `p8_c021_a_domain_same_authority_positive_control`, `p8_c021_different_domain_same_effective_authority_baseline`, `p8_c021_signature_envelope_negative_controls`, `p8_c021_wrong_state_root_control`, `p8_c021_parent_identity_diagnostics`, `p8_c021_previous_key_domain_binding_regression`, `p8_c021_wrong_chain_cold_boot_child_reopen`, `test_key`.

## Compatibility

Cross-network proofs signed by reused keys are rejected; local proof encoding is unchanged.

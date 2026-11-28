<!-- Series position 4 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/06d6616d9cdcad1be2085c156c15f3411be9bba0 -->
# fix(node): reject weak Ed25519 keys at trust boundaries

Commit: [`06d6616d9c`](https://github.com/jouliene/tycho/commit/06d6616d9cdcad1be2085c156c15f3411be9bba0)

Problem: Small-order public keys can verify forged signatures, and genesis can admit invalid validator sets. An operator can supply such keys at launch; a peer can also present them at network or proof boundaries.

Impact: Identity and validator authentication can accept an actor without the corresponding secret key.

Fix: Use strict key checks at node trust boundaries and refuse invalid validator sets in genesis. Preserve legacy VM behavior until its modifier is enabled.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `public_key_fields_reject_weak_keys`, `validator_set_is_unique_and_roundtrips`, `programmatic_zero_master_key_is_rejected`, `config_public_key_uses_explicit_option`, `parse_public_key_rejects_weak_keys`, `brief_validator_rejects_weak_public_keys`, `weak_certificate_public_keys_are_rejected`, `weak_peer_ids_are_not_public_keys`.

## Compatibility

Weak keys are rejected at affected admission and verification sites; genesis with such keys is refused.

Requires: tycho-types "fix(config): validate validator sets before admission"

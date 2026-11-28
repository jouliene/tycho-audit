<!-- Series position 1 of 8 in tycho-types. Published commit: https://github.com/jouliene/tycho-types/commit/777174179319fad6b088dd4a911ca684b6e10a59 -->
# fix(config): validate validator sets before admission

Commit: [`7771741793`](https://github.com/jouliene/tycho-types/commit/777174179319fad6b088dd4a911ca684b6e10a59)


Problem: A validator set can contain duplicate or weak public keys, an
invalid dictionary count, or a main subset too large for consensus.
Genesis or governance can supply such a set.

Impact: Consumers can disagree on validator identity or fail after a
malformed set is installed, potentially stopping block production.

Fix: Add explicit admission checks and retain lenient historical decoding.
Validate keys, weights, dictionary cardinality, and subset size.

Compatibility: Admission rejects previously accepted invalid sets; decoding
of existing stored sets is unchanged.

Requires: tycho-crypto "feat(ed25519): expose strict key authentication"

## Verification

- Per-commit build: `cargo check --tests with the sibling tycho-crypto patch; fixture commit also checked with --all-features` — passed on the test server.
- Series tip: `cargo test --all-features (233 unit tests, 9 doctests)`.
- Regression test names added or changed in this commit: `validator_set_duplicate_key_validity`, `validator_set_weak_key_validity`, `validator_set_validity_checks_dictionary_cardinality`.

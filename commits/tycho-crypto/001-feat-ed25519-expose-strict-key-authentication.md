<!-- Series position 1 of 1 in tycho-crypto. Published commit: https://github.com/jouliene/tycho-crypto/commit/2065336e1f897592d614ce418ea0e652a3400e10 -->
# feat(ed25519): expose strict key authentication

Commit: [`2065336e1f`](https://github.com/jouliene/tycho-crypto/commit/2065336e1f897592d614ce418ea0e652a3400e10)


Problem: Legacy verification accepts small-order public keys, including zero.
Anyone can forge a signature when such a key protects an action.

Impact: Contracts or validator admission using these keys can authenticate
an actor without knowledge of a secret key.

Fix: Add strict parsing and verification plus a decoded small-order check.
Keep the existing parsing and verification APIs unchanged.

Compatibility: The new APIs are opt-in; legacy verification is unchanged.

## Verification

- Per-commit build: `cargo check --tests` — passed on the test server.
- Series tip: `cargo test (7 unit tests)`.
- Regression test names added or changed in this commit: `small_order_check_allows_noncanonical_large_order_points`, `strict_verification_rejects_weak_keys_without_changing_legacy`.

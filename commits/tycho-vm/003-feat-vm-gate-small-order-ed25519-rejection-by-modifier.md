<!-- Series position 3 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/1f317d50c53b8aed371eac6f1650035209b5f681 -->
# feat(vm): gate small-order Ed25519 rejection by modifier

Commit: [`1f317d50c5`](https://github.com/jouliene/tycho-vm/commit/1f317d50c53b8aed371eac6f1650035209b5f681)


Problem: Legacy signature opcodes accept small-order public keys, including
zero, for which anyone can forge a signature in a contract.

Impact: A contract using such a key can authorize an arbitrary caller.
Changing opcode behavior unconditionally would alter existing chains.

Fix: Reject decoded small-order keys when the new behavior modifier is set.
Keep legacy opcode behavior with the modifier off.

Compatibility: CHKSIGNU, CHKSIGNS, and ED25519_CHKSIGNS results change only
when the modifier is enabled.

Requires: tycho-crypto "feat(ed25519): expose strict key authentication"

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

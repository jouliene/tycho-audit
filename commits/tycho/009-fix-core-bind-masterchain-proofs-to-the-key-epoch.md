<!-- Series position 9 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/d918091bfcb18c8a1788b1642a3665b442989b57 -->
# fix(core): bind masterchain proofs to the key epoch

Commit: [`d918091bfc`](https://github.com/jouliene/tycho/commit/d918091bfcb18c8a1788b1642a3665b442989b57)

Problem: Proof checking can use the validator set named inside the offered block without connecting it to the predecessor key epoch. Holders of an older set can sign such a candidate.

Impact: A node can accept a forged next masterchain block after rotation.

Fix: Require the proof's validator set to follow the trusted predecessor key block. Keep normal consecutive key-block verification.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `next_masterchain_proof_rejects_old_validator_set_after_key_block`.

## Compatibility

Proofs signed by a disconnected historical set are rejected.

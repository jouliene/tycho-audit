<!-- Series position 2 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/e1010c473d04dfe6ebd2ab2424a8ece47554a991 -->
# fix(weight): use one overflow-safe quorum threshold

Commit: [`e1010c473d`](https://github.com/jouliene/tycho/commit/e1010c473d04dfe6ebd2ab2424a8ece47554a991)

Problem: Consensus, proof checking, and slashing compute the two-thirds threshold with different arithmetic. A sufficiently high total weight can overflow an intermediate value.

Impact: Consumers can disagree on whether the same signatures satisfy a quorum, affecting block acceptance and fault attribution.

Fix: Share an exact non-overflowing threshold helper across consumers. Keep the threshold for ordinary weights unchanged.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `proof_checker_accepts_valid_high_weight_certificate`, `weight_threshold_is_strict_two_thirds_at_u64_boundaries`.

## Compatibility

Quorum decisions change only for the overflow range.

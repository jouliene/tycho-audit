<!-- Series position 62 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/8b194008dc87230531cdd3b15d5f8468ad8be721 -->
# fix(cli): align governance proposal domains and tuples

Commit: [`8b194008dc`](https://github.com/jouliene/tycho/commit/8b194008dc87230531cdd3b15d5f8468ad8be721)

Problem: CLI proposal votes and getter parsing use the old contract domain and tuple layout after governance source changes.

Impact: Operator-generated votes may be rejected, and proposal status can be decoded incorrectly.

Fix: Use the contract signing domain and parse the current proposal tuple, with regression coverage for generated payloads and getter values. Preserve the rc3 admission and validator-set preflight before resolving a vote.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `special_proposal_params_are_intrinsically_critical`, `vote_payload_signs_round_domain_but_keeps_compact_wire_body`, `proposal_getter_tuple_accepts_absent_prev_hash_and_preserves_score_order`.

## Compatibility

CLI-generated governance signatures follow the updated contract format.

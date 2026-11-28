<!-- Series position 23 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/159ddb56e755b4a7b0365e80f45f5368e06ee579 -->
# fix(config): reject unsafe blockchain configuration at admission

Commit: [`159ddb56e7`](https://github.com/jouliene/tycho/commit/159ddb56e755b4a7b0365e80f45f5368e06ee579)

Problem: A governance update, genesis file, or boot configuration can contain values that later divide by zero, exceed validator subset limits, or fail to decode at a required consumer.

Impact: A valid-looking update can stop collation or block acceptance across the network, and malformed genesis data can prevent startup.

Fix: Apply one admission predicate at state finalization, genesis, and boot; validate nested and mandatory parameters, cache rejected candidates, and keep malformed slasher parameters nonfatal. Exercise candidates through state finalization.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `generated_zerostate_runs_full_config_admission`, `embedded_system_contract_code_matches_current_sources`, `zero_execute_delimiter_does_not_panic`, `config_admission_keeps_previous_on_invalid_updates`, `config_account_candidates_reach_masterchain_state_finalization`, `consensus_config_rejects_unbounded_allocations`, `oversized_external_is_dropped_without_panicking`, `malformed_slasher_config_disables_slasher`.
- Live four-validator evidence: D2 S5: the baseline panicked on a zero work-unit divisor; the fixed network rejected invalid p28/p36 candidates, advanced after restart, and 439 stored masterchain IDs matched. See [D2 handoff](../../live-runs/D2-hostile-runs-handoff.md).

## Compatibility

Invalid config updates are rejected instead of becoming key blocks.

Requires: tycho-types "fix(config): validate validator sets before admission"

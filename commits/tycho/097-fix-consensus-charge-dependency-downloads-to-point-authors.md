<!-- Series position 97 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/f2e2a552ad0d3431facdae96444e6a4d0d30e954 -->
# fix(consensus): charge dependency downloads to point authors

Commit: [`f2e2a552ad`](https://github.com/jouliene/tycho/commit/f2e2a552ad0d3431facdae96444e6a4d0d30e954)

Problem: A validator can refer peers to missing points and consume shared download slots without a bound tied to the referring author.

Impact: Hostile references can delay honest dependency retrieval and consensus catch-up.

Fix: Bound downloads by referring author and round, preserve peer scheduling, and record unresolved dependencies. Cover quota and scheduling behavior in tests.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression tests: `hundred_validator_catch_up_uses_more_than_eight_author_slots`, `later_referrer_rescues_captured_download_and_broadcast_wakes_waiter`, `losing_author_waiters_release_quotas_during_download`, `unresolved_dependencies_yield_capacity_without_single_peer_censorship`.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

No protocol or block format change; excess downloads wait for quota.

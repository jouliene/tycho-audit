<!-- Series position 24 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/418e8d5a4b7d717aa112e990e2718ace54d650ab -->
# fix(cli): check configuration changes against node admission before sending

Commit: [`418e8d5a4b`](https://github.com/jouliene/tycho/commit/418e8d5a4b7d717aa112e990e2718ace54d650ab)

Problem: The config contract can store values that nodes reject when applying its dictionary.

Impact: A stored but rejected value blocks later configuration updates and can stall validator rotation without an early operator warning.

Fix: Preflight the complete candidate dictionary for parameter set, removal, proposal, and vote actions against node admission. Refuse candidates that remain rejected, allow repair of an already rejected dictionary, and require `--skip-admission-check` to bypass the guard deliberately.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- RC3 live run part 3 refused malformed p1 `set-param`, proposal generation, and voting; the config contract seqno stayed 0. The same proposal could be generated only with an explicit override. See [RC3 rerun](../../live-runs/d3/RC3-rerun-RESULT.md).
- RC3 live run part 4 refused an unrelated p14 update while stored p1 was rejected, then accepted the p1 repair without override. The repaired config became active at key block 527. See [D3b baseline](../../live-runs/d3/D3b-B-step7-RESULT.md) and [RC3 rerun](../../live-runs/d3/RC3-rerun-RESULT.md).

## Compatibility

Parameter actions gain an admission check. Operators can use the explicit override for proposals or exceptional writes; an admissible repair needs no override.

Requires: tycho [`159ddb56e7`](https://github.com/jouliene/tycho/commit/159ddb56e755b4a7b0365e80f45f5368e06ee579) (node configuration admission).

<!-- Series position 25 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/a008ee7dc555c3af5b19bc4cf68ce846388f748c -->
# feat(cli): report whether nodes accept the stored configuration

Commit: [`a008ee7dc5`](https://github.com/jouliene/tycho/commit/a008ee7dc555c3af5b19bc4cf68ce846388f748c)

Problem: Operators cannot directly see whether the config contract stores values that nodes reject.

Impact: A rejected dictionary can silently block future updates and elections while the active node configuration remains older.

Fix: Add read-only `tool bc check-config` output with active/stored differences, raw differing values, and an admission verdict; use the direct BOC encoder.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- RC3 live run part 3 reported `equals_active: true` and `admission: accepted` on the normal network. Part 4 reported `admission: rejected`, `config param 1: cell underflow` during the stuck interval, then equal and accepted after the repair at key block 527. See [RC3 rerun](../../live-runs/d3/RC3-rerun-RESULT.md) and the [rc2 late-repair baseline](../../live-runs/d3/D3b-B-step7-RESULT.md).

## Compatibility

The command is read-only; existing RPC and configuration formats are unchanged.

Requires: tycho [`159ddb56e7`](https://github.com/jouliene/tycho/commit/159ddb56e755b4a7b0365e80f45f5368e06ee579) (node configuration admission) and [`418e8d5a4b`](https://github.com/jouliene/tycho/commit/418e8d5a4b7d717aa112e990e2718ace54d650ab) (CLI admission helpers).

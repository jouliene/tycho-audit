<!-- Series position 26 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/ac97a2e31d896ddb4e497c75e99c5ed49efcd969 -->
# fix(cli): require an explicit flag for direct validator set writes

Commit: [`ac97a2e31d`](https://github.com/jouliene/tycho/commit/ac97a2e31d896ddb4e497c75e99c5ed49efcd969)

Problem: Direct writes to validator set parameters 32 through 37 bypass the governance switch sequence.

Impact: In v1.0.0, a set change while the previous switch is pending can permanently stop every validator.

Fix: Require `--allow-validator-set` for direct parameter writes and parameter proposal/vote actions; scope the flag to parameter actions and cover the full range in tests and CLI documentation.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- RC3 live run part 3 refused unflagged `set-param 34` and `set-param 35` before sending; the config contract seqno stayed 0. See [RC3 rerun](../../live-runs/d3/RC3-rerun-RESULT.md).
- This is an operator guard for [issue 01](../../issues/ISSUE-tycho-01-vset-change-during-pending-switch.md). The underlying validator-switch failure remains open.

## Compatibility

Scripts that intentionally write validator set parameters must pass the explicit flag. The flag does not alter node consensus behavior.

Requires: tycho [`418e8d5a4b`](https://github.com/jouliene/tycho/commit/418e8d5a4b7d717aa112e990e2718ace54d650ab) (CLI parameter-action admission helpers).

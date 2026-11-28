<!-- Series position 18 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/9fde75367630c34574df37ed540a07f0ecbe1535 -->
# fix(collator): recover only unburned shard fees

Commit: [`9fde753676`](https://github.com/jouliene/tycho/commit/9fde75367630c34574df37ed540a07f0ecbe1535)

Problem: Fee recovery reads the shard fee total before burning. Governance can enable a positive fee-burn fraction, making the recovered amount larger than the remaining validator fee pool.

Impact: Masterchain collation underflows the pool and fails repeatedly.

Fix: Recover the post-burn shard amount. With burning disabled, the result matches the prior block calculation.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `burned_shard_fees_are_not_recovered`.
- Live four-validator evidence: D2 S4: the baseline halted under full fee burn; the fixed network advanced after restart and 161 common masterchain block IDs matched. See [D2 handoff](../../live-runs/D2-hostile-runs-handoff.md).

## Compatibility

Masterchain value flow changes when fee burning is enabled.

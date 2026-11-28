<!-- Series position 101 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/77b23aadd10c45f910449d6e1eaa05428fb98fcb -->
# fix(consensus): shorten the default ban for a reached query limit

Commit: [`77b23aadd1`](https://github.com/jouliene/tycho/commit/77b23aadd10c45f910449d6e1eaa05428fb98fcb)

Problem: A validator resumed after a short pause can process queued honest traffic in one burst and reach its receiver query limit.

Impact: The former built-in default bans honest peers for 24 hours and can stop the paused validator's own point production.

Fix: Set the built-in `QueryLimitReached` ban to two minutes and pin the default table in a regression test.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- The [D3b rc2 run](../../live-runs/d3/D3b-F-step12-13-RESULT.md) reproduced a 10-second pause that banned three honest peers; a manually configured two-minute ban restored own points after expiry.
- [RC3 live run part 2](../../live-runs/d3/RC3-rerun-RESULT.md) used generated default config with no ban table. A 10-second pause banned two peers at 10:43:37 UTC; both were unbanned at 10:45:37, and the next own point followed 15 ms after the first removal. MC continued and 79 common stored block IDs matched across all four nodes.

## Compatibility

Generated partial configs use the new built-in default. Existing configs written with `init config --all` or a custom full ban table keep their explicit duration and need an operator edit to use `2m`.

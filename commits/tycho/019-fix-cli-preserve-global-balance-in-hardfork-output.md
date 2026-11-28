<!-- Series position 19 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/1e4daf2252f645d60ed11b55b2d254f1a40d7b2c -->
# fix(cli): preserve global balance in hardfork output

Commit: [`1e4daf2252`](https://github.com/jouliene/tycho/commit/1e4daf2252f645d60ed11b55b2d254f1a40d7b2c)

Problem: The hardfork tool rebuilds global_balance from masterchain-only balance and omits supply held by shards. An operator can use this tool for a hardfork state.

Impact: The generated state loses the cross-shard global balance and can fail supply accounting after launch.

Fix: Carry the full prior global balance into the output and report any gap for operator review.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `hardfork_preserves_global_balance_in_saved_master_state`.

## Compatibility

Newly generated hardfork state contains the preserved balance; existing state files are unchanged.

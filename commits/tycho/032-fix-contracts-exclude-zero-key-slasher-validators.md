<!-- Series position 32 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/68fa1aaf1e221bade8dab41b6f4850f66674ab62 -->
# fix(contracts): exclude zero-key slasher validators

Commit: [`68fa1aaf1e`](https://github.com/jouliene/tycho/commit/68fa1aaf1e221bade8dab41b6f4850f66674ab62)

Problem: The slasher stores a zero validator key and accepts forged batch signatures under the legacy VM verifier.

Impact: Anyone can submit batches as that validator and advance its replay counter.

Fix: Omit zero-key validators when syncing the set and reject a zero key in existing state. Add a forgery regression and maximum-size gas measurement.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `accepts a maximum-validator batch within external gas limits`, `rejects a forged batch from a zero-key validator`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

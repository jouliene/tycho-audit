<!-- Series position 43 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/7caf7708738b251985e3df6b68f9925c53608d69 -->
# fix(contracts): keep PoA whitelist closed when empty

Commit: [`7caf770873`](https://github.com/jouliene/tycho/commit/7caf7708738b251985e3df6b68f9925c53608d69)

Problem: Removing the final address collapsed the whitelist to null, which the admission check interpreted as unrestricted.

Impact: A manager removal could allow any wallet to stake in a PoA election.

Fix: Persist whether whitelist management has begun and enforce membership even when the dictionary is empty.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `keeps admission closed after the manager removes the last address`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

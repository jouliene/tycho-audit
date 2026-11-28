<!-- Series position 14 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/24fcc320d9be33410c25dbfaf456414374a189f6 -->
# fix(control): seed account reads from reopened master state

Commit: [`24fcc320d9`](https://github.com/jouliene/tycho/commit/24fcc320d9be33410c25dbfaf456414374a189f6)

Problem: After restart, the control server reads a masterchain account before its startup cache has seen a new master block. An operator can run node status in this interval.

Impact: The status request fails until the next masterchain block arrives.

Fix: Initialize the account-read cache from the reopened master state. Keep subsequent block-driven refresh behavior.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

No separate compatibility claim was recorded in the commit.

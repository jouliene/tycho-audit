<!-- Series position 45 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/5f23c299b01892de1550085124eace9b733b3b7d -->
# fix(contracts): reject small-order validator keys

Commit: [`5f23c299b0`](https://github.com/jouliene/tycho/commit/5f23c299b01892de1550085124eace9b733b3b7d)

Problem: The legacy VM signature check accepts forged proofs of possession for Ed25519 points of small order.

Impact: An outsider can register a forgeable validator key and have it included in the next validator set.

Fix: Reject all 14 accepted small-order encodings before checking a stake signature.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects a forged stake signed by a small-order validator key`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

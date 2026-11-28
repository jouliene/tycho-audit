<!-- Series position 47 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/a785d85f74e606c303faa5cf9b695da4d46a1d6a -->
# fix(contracts): sort election timestamps across uint32 range

Commit: [`a785d85f74`](https://github.com/jouliene/tycho/commit/a785d85f74e606c303faa5cf9b695da4d46a1d6a)

Problem: Negating a uint32 registration time into a signed 32-bit sort key overflows from 2038 onward.

Impact: Election finalization fails after the signed timestamp boundary.

Fix: Use an unsigned complemented timestamp that preserves reverse chronological ordering.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `forms elections after the signed 32-bit timestamp boundary`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

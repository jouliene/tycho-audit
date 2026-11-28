<!-- Series position 41 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/6cadd3e914dde1cbc12290e1ff71bd20e0812c68 -->
# fix(contracts): rate limit costly slasher batch validation

Commit: [`6cadd3e914`](https://github.com/jouliene/tycho/commit/6cadd3e914dde1cbc12290e1ff71bd20e0812c68)

Problem: A validator could repeatedly submit a malformed near-maximum batch that consumed nearly one million gas before external acceptance.

Impact: Rejected messages consumed collator work without advancing the validator batch window.

Fix: Check the sequence window before acceptance, then commit its advancement before walking the history dictionary so malformed replays are rejected cheaply.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `charges a malformed maximum-size batch once and rejects its replay early`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

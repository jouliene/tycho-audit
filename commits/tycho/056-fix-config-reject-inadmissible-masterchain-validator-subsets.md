<!-- Series position 56 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/1e6df80a044fd53ed32fd44bfef112694eec415c -->
# fix(config): reject inadmissible masterchain validator subsets

Commit: [`1e6df80a04`](https://github.com/jouliene/tycho/commit/1e6df80a044fd53ed32fd44bfef112694eec415c)

Problem: Config confirmed elector results whose effective masterchain subset was outside the node admission range.

Impact: An election could finish while the node refused the resulting config, stalling rotation and governance.

Fix: Reject subsets outside 3 to 253 members, exercise both boundaries and the 253-member accepted case, and keep the retry test within admission bounds.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `accepts 254 validators with a 253-member masterchain subset`, `recovers only once from a real config rejection`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

<!-- Series position 83 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/f3ea1a12b0c92ed6e227bc1c29591fa0aab70f57 -->
# test(cli): align embedded regressions with launch defaults

Commit: [`f3ea1a12b0`](https://github.com/jouliene/tycho/commit/f3ea1a12b0c92ed6e227bc1c29591fa0aab70f57)

Problem: Two CLI fixtures still treated fee collector parameter 3 as a normal proposal and left the genesis global ID at zero.

Impact: The workspace test run failed after making fee redirection critical and requiring an explicit replay domain.

Fix: Use an optional noncritical parameter for the vote regression, and set a nonzero global ID in admission fixtures. All 24 genesis CLI unit tests pass.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

No separate compatibility claim was recorded in the commit.

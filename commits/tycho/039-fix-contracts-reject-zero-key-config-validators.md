<!-- Series position 39 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/b40afe5cd96c75f31af0ecdf13fa08e2b818a201 -->
# fix(contracts): reject zero-key config validators

Commit: [`b40afe5cd9`](https://github.com/jouliene/tycho/commit/b40afe5cd96c75f31af0ecdf13fa08e2b818a201)

Problem: An all-zero key in the current validator set could authenticate a crafted internal vote.

Impact: Anyone could cast that validator weight under the legacy VM signature verifier.

Fix: Reject the zero key before checking the vote signature and cover a forged vote.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects a forged internal vote from a zero-key validator`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

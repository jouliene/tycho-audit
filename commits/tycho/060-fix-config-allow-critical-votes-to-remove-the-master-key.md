<!-- Series position 60 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/e633396ecd4667e0a981932efd4ec3fe1a7d8a74 -->
# fix(config): allow critical votes to remove the master key

Commit: [`e633396ecd`](https://github.com/jouliene/tycho/commit/e633396ecd4667e0a981932efd4ec3fe1a7d8a74)

Problem: Governance could not clear the launch master key because null failed key validation.

Impact: The network could not retire master authority by a critical vote.

Fix: Permit null only in the critical proposal path while retaining the zero-key master-action guard and rejecting weak nonzero keys.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `removes and restores the master key through critical proposals`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

<!-- Series position 86 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/262b9e2751e0538db3d9279ac1bcfc07a38fe460 -->
# test(elector): exercise the real config bounce path

Commit: [`262b9e2751`](https://github.com/jouliene/tycho/commit/262b9e2751e0538db3d9279ac1bcfc07a38fe460)

Problem: The bounce regression injected a synthetic response and did not execute a failing config transaction.

Impact: The actual bounce envelope and elector recovery path were untested.

Fix: Route the elector update through an uninitialized config account and replay its emitted bounce.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.

## Compatibility

No separate compatibility claim was recorded in the commit.

<!-- Series position 51 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/1e72caa9bc49be49a022e1f9a3938072a418aa33 -->
# fix(contracts): retry failed elections after parameter changes

Commit: [`1e72caa9bc`](https://github.com/jouliene/tycho/commit/1e72caa9bc49be49a022e1f9a3938072a418aa33)

Problem: The failed flag blocked later ticks even after governance changed election requirements.

Impact: A previously failed election waited for another stake before it could complete.

Fix: Re-evaluate the registered participants on each eligible tick.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `retries a failed election on the next tick after governance lowers the validator minimum`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

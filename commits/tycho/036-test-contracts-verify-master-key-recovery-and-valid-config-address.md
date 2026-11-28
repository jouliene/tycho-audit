<!-- Series position 36 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/b2ee2d77ee94690c0659ba06decd37a04814a2fc -->
# test(contracts): verify master key recovery and valid config address

Commit: [`b2ee2d77ee`](https://github.com/jouliene/tycho/commit/b2ee2d77ee94690c0659ba06decd37a04814a2fc)

Problem: An inverted artifact assertion passed for every wrong binary, while recovery after master-key removal and a valid param-0 update lacked positive coverage.

Impact: The test suite could conceal an incorrect staged binary and could not demonstrate that governance restores master control.

Fix: Remove the misleading artifact assertion and exercise critical key restoration and a valid param-0 master action.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `accepts a master action that preserves config parameter zero`, `restores a removed master key through a critical proposal`.

## Compatibility

No separate compatibility claim was recorded in the commit.

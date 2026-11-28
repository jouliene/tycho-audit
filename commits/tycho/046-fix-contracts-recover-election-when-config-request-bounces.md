<!-- Series position 46 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/df23aa678dc190893205899bab9b9859bbf8cdfd -->
# fix(contracts): recover election when config request bounces

Commit: [`df23aa678d`](https://github.com/jouliene/tycho/commit/df23aa678dc190893205899bab9b9859bbf8cdfd)

Problem: A bounced validator-set update left the finished election pending forever, with frozen stake inaccessible.

Impact: A config execution failure or missing destination could halt future elections and lock validator funds.

Fix: Match bounced config requests by opcode, sender and election id, then run the rejection refund path.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `returns frozen stakes when the config update message bounces`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

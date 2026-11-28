<!-- Series position 85 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/bcf919ce30b4db497065447b3e2d27b8a629b3bc -->
# fix(config): cap extra-currency targets and mints

Commit: [`bcf919ce30`](https://github.com/jouliene/tycho/commit/bcf919ce30b4db497065447b3e2d27b8a629b3bc)

Problem: Configuration could combine an unbounded extra-currency target with a later one-time mint.

Impact: Adding the minted amount to the global balance could overflow during masterchain collation.

Fix: Cap target and per-block mint amounts at admission and cover the exact boundary in a collation admission test.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

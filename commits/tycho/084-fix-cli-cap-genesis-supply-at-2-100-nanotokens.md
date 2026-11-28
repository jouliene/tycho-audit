<!-- Series position 84 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/f83a147dc3a204aab965b1954f01c99e4dfbd220 -->
# fix(cli): cap genesis supply at 2^100 nanotokens

Commit: [`f83a147dc3`](https://github.com/jouliene/tycho/commit/f83a147dc3a204aab965b1954f01c99e4dfbd220)

Problem: admission arithmetic assumes a bounded initial token supply, but genesis could exceed it.

Impact: static reward and price caps would no longer guarantee checked token arithmetic stays in range.

Fix: reject a built zerostate whose total token balance exceeds 2^100 nanotokens.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `genesis_supply_is_bounded_by_admission_invariant`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

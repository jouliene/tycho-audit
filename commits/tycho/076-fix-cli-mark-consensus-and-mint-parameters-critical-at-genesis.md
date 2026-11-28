<!-- Series position 76 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/e2a674544053f2c5a0a7ba47e1b132b19463f079 -->
# fix(cli): mark consensus and mint parameters critical at genesis

Commit: [`e2a6745440`](https://github.com/jouliene/tycho/commit/e2a674544053f2c5a0a7ba47e1b132b19463f079)

Problem: The genesis critical list omitted validator-set overrides, mint controls, and fee destinations, while CLI classification omitted parameter 11.

Impact: Ordinary proposals could change consensus membership or monetary routing, and CLI proposals for parameter 11 used the wrong class.

Fix: Extend the default critical list and align the CLI intrinsic critical set with the contract.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

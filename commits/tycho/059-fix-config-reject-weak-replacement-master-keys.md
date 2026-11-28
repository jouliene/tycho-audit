<!-- Series position 59 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/60d4c6d67ed81de85a3eaf8fd35d914e7c8bd92c -->
# fix(config): reject weak replacement master keys

Commit: [`60d4c6d67e`](https://github.com/jouliene/tycho/commit/60d4c6d67ed81de85a3eaf8fd35d914e7c8bd92c)

Problem: Both master and governance key-rotation paths accepted small-order public keys.

Impact: Such a replacement could leave the retained master path unusable or forgeable.

Fix: Share the elector small-order-key predicate with Config and reject weak keys on both rotation paths and at proposal creation.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects a weak replacement master key`, `rejects a proposal to replace the master key with a weak key`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

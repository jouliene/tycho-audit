<!-- Series position 89 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/07d0883175770d4ef059a9d8ce19926734b890a9 -->
# build(network): update h2 transport lock entry

Commit: [`07d0883175`](https://github.com/jouliene/tycho/commit/07d0883175770d4ef059a9d8ce19926734b890a9)

Problem: The locked HTTP/2 transport dependency lags the tested transport version.

Impact: Reproducible builds use the older h2 package until the lockfile is updated.

Fix: Update the h2 lock entry and its checksum without changing source dependency requirements.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

No separate compatibility claim was recorded in the commit.

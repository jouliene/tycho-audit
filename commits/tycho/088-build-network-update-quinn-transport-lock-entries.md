<!-- Series position 88 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/cb40be097e4c1978af4438e7dd99823f948cf0b4 -->
# build(network): update quinn transport lock entries

Commit: [`cb40be097e`](https://github.com/jouliene/tycho/commit/cb40be097e4c1978af4438e7dd99823f948cf0b4)

Problem: The transport lockfile pins older quinn components than the tested dependency family.

Impact: Locked builds miss the transport versions used for the verified network line.

Fix: Update only the quinn family and its required lock entries; source dependency requirements remain unchanged.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

No separate compatibility claim was recorded in the commit.

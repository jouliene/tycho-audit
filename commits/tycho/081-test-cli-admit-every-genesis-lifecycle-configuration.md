<!-- Series position 81 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/2e5bd97aa34c316675a82f8f721bb0627c55244a -->
# test(cli): admit every genesis lifecycle configuration

Commit: [`2e5bd97aa3`](https://github.com/jouliene/tycho/commit/2e5bd97aa34c316675a82f8f721bb0627c55244a)

Problem: The lifecycle test used simplified executor flags and changed a fee address with an invalid 32-bit value, without running node admission between transitions.

Impact: It could pass while production rejected a configuration or interpreted signed messages differently.

Fix: Match production executor behavior, use a valid fee address and an admitted optional proposal, and validate each resulting configuration against its predecessor.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).

## Compatibility

No separate compatibility claim was recorded in the commit.

<!-- Series position 72 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/2a36415a16ec075829fec3a5e5c4f68ff7867929 -->
# fix(cli): verify genesis public library keys

Commit: [`2a36415a16`](https://github.com/jouliene/tycho/commit/2a36415a16ec075829fec3a5e5c4f68ff7867929)

Problem: Zerostate assembly could publish a library under a dictionary key different from its cell root hash.

Impact: VM library resolution could fail for an apparently published genesis library.

Fix: Reject mismatched public library keys before export and pin the rejection with a Rust fixture.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `zerostate_rejects_public_library_under_wrong_key`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

<!-- Series position 63 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/18a0b692b5b82a3638901db1c315c080d71479b4 -->
# fix(config): keep signed votes valid across proposal extensions

Commit: [`18a0b692b5`](https://github.com/jouliene/tycho/commit/18a0b692b5b82a3638901db1c315c080d71479b4)

Problem: Proposal expiry was part of the signed vote domain, so extending a proposal invalidated votes already in flight.

Impact: A funded outsider could repeatedly extend a proposal and block governance votes.

Fix: Sign the proposal instance ID without expiry in the Config contract and TypeScript wrapper; the contract still checks expiry from proposal state. Rust CLI support follows in the CLI port commit.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `keeps an in-flight vote valid when a proposal expiry is extended`.

## Compatibility

In-flight votes signed with the former expiry domain need to be reissued.

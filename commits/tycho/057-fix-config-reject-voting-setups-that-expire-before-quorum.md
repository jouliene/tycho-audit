<!-- Series position 57 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/36e40d2f5cf5b6e9aeb6ff3ef551b604af36deb8 -->
# fix(config): reject voting setups that expire before quorum

Commit: [`36e40d2f5c`](https://github.com/jouliene/tycho/commit/36e40d2f5cf5b6e9aeb6ff3ef551b604af36deb8)

Problem: A validly shaped voting setup could expire before its required validator-set rotations and malformed parameter 11 proposals consumed rounds.

Impact: Governance could become unable to repair its own voting rules.

Fix: Require enough storage lifetime for every required win and reject invalid voting setups at proposal creation as well as installation.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `rejects a voting setup that expires before its required rotations`, `rejects an unwinnable parameter 11 proposal at creation`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

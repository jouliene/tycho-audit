<!-- Series position 54 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/92ed2087d6fcb1a75843cec77dd58e06a703422a -->
# fix(contracts): preserve PoA whitelist across code upgrades

Commit: [`92ed2087d6`](https://github.com/jouliene/tycho/commit/92ed2087d6fcb1a75843cec77dd58e06a703422a)

Problem: PoA upgrades with arguments reset the managed whitelist, while legacy PoA data lacks the enabled bit.

Impact: A reupgrade silently opened admission and an unmigrated legacy account could fail to parse.

Fix: Preserve current PoA policy and migrate legacy PoA data to closed admission.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `preserves a managed whitelist during PoA code upgrade with arguments`, `migrates legacy PoA data without an enabled bit to closed admission`.

## Compatibility

Review for coordinated deployment on an existing network; the change can affect admission, signatures, or block production. The frozen line was tested as a fresh network.

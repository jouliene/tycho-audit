<!-- Series position 79 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/d2af95fce8f098bd245738add6fa354f0e15f8aa -->
# fix(cli): require explicit choices for legacy contract binaries

Commit: [`d2af95fce8`](https://github.com/jouliene/tycho/commit/d2af95fce8f098bd245738add6fa354f0e15f8aa)

Problem: The genesis template forced a sourceless minter choice, and wallet helpers could deploy legacy binaries without an explicit opt-in.

Impact: Operators could launch or use unaudited contracts unintentionally.

Fix: Omit the default minter, require explicit legacy wallet and account choices, print binary notices with code roots, and list every genesis account code root.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `legacy_account_generation_requires_opt_in`, `default_template_generates_without_a_legacy_minter`.

## Compatibility

No separate compatibility claim was recorded in the commit.

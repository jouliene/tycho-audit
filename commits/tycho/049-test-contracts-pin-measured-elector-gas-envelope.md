<!-- Series position 49 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/e78b3b1997a0617711ca76822d689f65363b262b -->
# test(contracts): pin measured elector gas envelope

Commit: [`e78b3b1997`](https://github.com/jouliene/tycho/commit/e78b3b1997a0617711ca76822d689f65363b262b)

Problem: Elector gas cost grows with validator and participant counts, but the safe launch envelope lacked a measured regression test.

Impact: A configuration change could make scheduled election ticks exceed the gas budget.

Fix: Pin measured costs at the recommended validator maximum and participant bound, and document the unsafe former default.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Jest contract suite at this commit: passed. The final contract suite passed 69 tests in seven suites.
- Regression test names in the commit diff: `measures the full election matrix`, `measures other participant-dependent election paths`, `pins the recommended maximum at twice as many participants`, `keeps 1095 participants within half the tick budget at 400 validators`, `documents that the default 1000-validator election exceeds the tick budget`.

## Compatibility

No separate compatibility claim was recorded in the commit.

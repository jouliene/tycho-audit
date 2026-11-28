<!-- Series position 2 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/eb7626802c058c686ef41a14d92950d87df47388 -->
# fix(executor): enforce raw extra-currency entry limit

Commit: [`eb7626802c`](https://github.com/jouliene/tycho-vm/commit/eb7626802c058c686ef41a14d92950d87df47388)


Problem: The action phase checks the extra-currency count after the entry
limit rather than at it. A sender can create a message with three raw entries.

Impact: Such a send is accepted even though it exceeds the configured
transaction limit, making action results inconsistent with the policy.

Fix: Stop normalization at the entry limit and return action code 44.
Keep the limit and normal smaller sends unchanged.

Compatibility: Sends with exactly three raw extra-currency entries now fail.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression test names added or changed in this commit: `strict_send_enforces_extra_currency_count_limit`, `ordinary_transaction_enforces_extra_currency_count_limit`, `ordinary_send_rejects_shared_zero_currency_dict`.

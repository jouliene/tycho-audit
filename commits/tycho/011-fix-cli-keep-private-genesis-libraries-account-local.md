<!-- Series position 11 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/b169408dbe6c46e7c98fae7f9b5a67ebb7fab794 -->
# fix(cli): keep private genesis libraries account-local

Commit: [`b169408dbe`](https://github.com/jouliene/tycho/commit/b169408dbe6c46e7c98fae7f9b5a67ebb7fab794)

Problem: Zerostate construction publishes every account library in the global dictionary, even when its public flag is clear. A genesis operator can include a private library in an account.

Impact: Other accounts can resolve code intended to stay account-local.

Fix: Publish only entries marked public while preserving both public and private libraries in their owning account.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `zerostate_exports_only_public_account_libraries`, `zerostate_shared_public_root_has_all_and_only_public_publishers`, `zerostate_private_holders_do_not_join_another_holders_publication`, `zerostate_all_private_holders_leave_the_global_dictionary_empty`, `zerostate_embedded_minter_preserves_exact_library_entries`, `zerostate_second_account_vm_resolves_public_but_not_unshared_private_library`.

## Compatibility

New genesis global-library contents exclude private entries; existing chain data is unchanged.

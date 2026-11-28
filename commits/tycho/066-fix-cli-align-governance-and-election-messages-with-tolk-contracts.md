<!-- Series position 66 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/6aaadff3f7b72e2d6f9b85e469307e9ce7d7eb0a -->
# fix(cli): align governance and election messages with Tolk contracts

Commit: [`6aaadff3f7`](https://github.com/jouliene/tycho/commit/6aaadff3f7b72e2d6f9b85e469307e9ce7d7eb0a)

Problem: CLI votes use an earlier proposal tuple and signing domain, while launch messages need to match the embedded Tolk contracts.

Impact: Validator votes and election messages can be rejected after genesis, leaving governance or rotation unusable.

Fix: Decode the proposal instance, sign the final vote domain without expiry, expose removal proposals, and test master, proposal, vote, stake, recovery, and slasher messages against the verified embedded code. Carry the rc3 admission controls into the newly exposed removal-proposal action.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression test names in the commit diff: `embedded_config_accepts_cli_master_action_with_signature_id`, `embedded_config_accepts_cli_proposal_and_vote`, `embedded_elector_accepts_cli_stake_with_signature_id`, `embedded_elector_releases_credit_for_cli_recovery_message`, `embedded_slasher_accepts_node_batch_with_signature_id`.

## Compatibility

CLI votes follow the final Config contract signing domain; earlier votes need to be reissued.

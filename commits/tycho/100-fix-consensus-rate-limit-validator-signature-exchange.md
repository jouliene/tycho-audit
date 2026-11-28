<!-- Series position 100 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/de057da9294eff8b04b4ad4bb312d912837f9cba -->
# fix(consensus): rate limit validator signature exchange

Commit: [`de057da929`](https://github.com/jouliene/tycho/commit/de057da9294eff8b04b4ad4bb312d912837f9cba)

Problem: A validator can send signature exchange requests without a per-peer rate bound.

Impact: Excess requests consume validator CPU and message processing capacity.

Fix: Rate limit signature requests at the validator RPC and session boundaries and test the limit.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression tests: `one_peer_cannot_trigger_unbounded_signature_checks`, `service_drops_excess_queries_before_signature_exchange`.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

Message formats are unchanged; excess requests are throttled.

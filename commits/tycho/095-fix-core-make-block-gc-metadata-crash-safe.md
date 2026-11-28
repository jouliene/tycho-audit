<!-- Series position 95 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/11a3504024486256b14ccfed181d31500853de22 -->
# fix(core): make block GC metadata crash safe

Commit: [`11a3504024`](https://github.com/jouliene/tycho/commit/11a3504024486256b14ccfed181d31500853de22)

Problem: Batched block garbage collection could expose deleted blobs before the corresponding id metadata was durable. An interrupted run left orphan ids that startup did not repair.

Impact: A crash during GC could make later block reads fail or strand stale block ids across shards.

Fix: Commit GC id metadata atomically with each deletion batch, repair orphan ids at blob-storage initialization, and cover interrupted batches across shards.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- Regression tests: `block_gc_survives_sigkill_after_cas_deletion_across_shards`, `block_gc_survives_sigkill_after_intermediate_batch`, `init_repairs_orphaned_id_from_legacy_gc_batch`.
runtime evidence: pending

D3 frozen-runtime certification is in progress; D2 did not exercise this rc2 fix.

## Compatibility

No block or storage format changes; startup repairs previously orphaned ids.

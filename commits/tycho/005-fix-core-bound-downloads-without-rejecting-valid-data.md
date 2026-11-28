<!-- Series position 5 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/f6bdd75eec1ab322837b496102c9273e7f31fa94 -->
# fix(core): bound downloads without rejecting valid data

Commit: [`f6bdd75eec`](https://github.com/jouliene/tycho/commit/f6bdd75eec1ab322837b496102c9273e7f31fa94)

Problem: Compressed peer streams can expand far beyond their advertised size or arrive too slowly, while a ratio-only decoder also rejects honest local blocks that compress above tenfold. A peer or message sender can trigger these cases.

Impact: A node can exhaust memory during sync or stop reading its own block; archive sync can also stall on a highly compressible valid archive.

Fix: Apply absolute decoded budgets and a configurable rate floor, require complete bounded state streams, and spill large archives to temporary files. Accept valid local compression and avoid blaming peers for local policy errors.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `finalized_block_exceeds_tenfold_ratio_from_external_messages`, `archive_writer_accounts_for_allowed_decompression`, `downloaded_bundle_size_is_aggregate_and_uses_actual_file_lengths`, `persistent_state_budget_counts_existing_and_new_output`, `persistent_state_budget_enforces_shared_limit`, `download_compressed_with_prefix_is_chunk_independent`, `download_rejects_declared_size_above_absolute_limit_before_requests`, `download_rejects_aggregate_split_state_size_above_absolute_limit`.
- Live four-validator evidence: D2 S3: the baseline stopped archive progress after a highly compressible block; the fixed four-validator network advanced and a new node downloaded the archive. See [D2 handoff](../../live-runs/D2-hostile-runs-handoff.md).

## Compatibility

Oversized or incomplete peer streams now fail; valid legacy archive blocks and highly compressible local data remain accepted.

# Part B / C S5 isolated configuration admission matrix

**Completed with one delivery limit.** Across 92 manifest labels, 91 invalid
configuration candidates were rejected by all four RC2 validators at one
masterchain candidate block, with the active raw parameter and cached
configuration key-block seqno unchanged, followed by four more masterchain
blocks in four-node agreement. The p0 malformed raw candidate was submitted
twice but never exposed to node admission; its previous configuration remained
active and the four validators continued in agreement. It is
`NOT_DELIVERED`, not an admission PASS.

Frozen RC2 binary SHA-256:
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
Source: all five checkouts in the user-designated `v2/work/rc2` workspace at
`audited/v1.0.0-rc2`; node commit `f1236188d`.

The 92-row manifest is `B-isolated-manifest.tsv`. The normalized, ordered
92-row result is `B-certified-results.tsv`, with its source root named on each
row. Original results are retained in `B-isolated-results.tsv` (first root)
and `B-isolated-v2-results.tsv` (second root). The first root contains 73 PASS,
one p0 NOT_DELIVERED, and the failed *test expectation* at index 75. All four
nodes rejected that p29 candidate under an earlier guard; the generator was
corrected and index 75 plus the remaining 17 labels all PASSed in the second
root. `B-p29-mistarget-RESULT.md` explains the correction and preserves the
original failure. No release-code failure is inferred from that harness error.

Full per-case logs, RPC snapshots, candidate bytes, binary/tool hashes, and
stopped databases remain at:

- `<server-workdir>/net/d3-config-isolated/cases/`
- `<server-workdir>/net/d3-config-isolated-v2/cases/`

The `key_block=false` field in the raw result rows is an inference from the
unchanged RPC `getBlockchainConfig.seqno`, not a direct decode of each candidate
block header. In RC2, the RPC cache updates that seqno when it processes a
key block containing config (`rpc/src/state/mod.rs`, `update_mc_block_cache`).
All positive-result candidate networks were stopped by the runner; the final
server check found zero active `tycho` processes.

The separate valid-after-invalid bookend is still required before calling
Part B complete. Part C S5 uses this same admission matrix evidence.

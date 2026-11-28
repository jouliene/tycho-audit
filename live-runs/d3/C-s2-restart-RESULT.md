# Part C S2: post-input restart

**Result: PASS.** Release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho and all four sibling repositories at `audited/v1.0.0-rc2`.

After both shard-source and masterchain-source `addr_var` inputs had executed on `d3-rc2-kill-a1`, all four nodes were stopped and restarted. Nine samples spanning 120 seconds produced 36/36 healthy status responses. Common MC height advanced 545→579, with no same-height sampled block ID disagreement. A complete stored-block comparison found 621 common keys (585 MC and 36 shard), zero mismatches. See `C-s2-restart-samples.tsv` and `C-s2-restart-block-comparison.json`. Full logs remain under `<server-workdir>/net/d3-rc2-kill-a1/`.

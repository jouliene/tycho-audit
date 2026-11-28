# Part B: validator-voted p40 proposal

**Result: PASS.** Frozen release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho and all four sibling repositories are at `audited/v1.0.0-rc2` in the user-designated workspace.

On fresh election network `d3-rc2-govern-a1` (`global_id=-20261134`), the CLI created an ordinary (`is_critical=false`) proposal to set p40 to the raw p14 value, hash `9491c0a96d5b95c11b02f1cffa6d20c88f65fd5a2167379213c701f1be0a140f`. It was delivered through the embedded config contract, then all four validators voted using the release binary's `elect vote` CLI. This produced one win; `list-proposals` reported four voters and `wins=1` while p40 remained absent.

The election clients' later automatic stake attempts missed a short election window and depleted their wallet balances. After funding the four validator wallets from the test giver, `elect once` placed four 30,000-token stakes in election `1795807469` (total 120,000). The embedded elector activated a new validator set at key block 185; the p40 proposal reset its voters for the new set, retaining one win. The same four validators voted again. The proposal disappeared from the active list and p40 became effective in key block 198. All four RPC endpoints returned the same p40 raw BOC and config key seqno 198 (`B-p40-effective-all.txt`). `B-p40-vote-monitor.tsv` records the first win, set change, second vote window, and effective key block. The four nodes remained in agreement (`B-govern-block-comparison.json`).

Full node, election, proposal and vote logs remain under `<server-workdir>/net/d3-rc2-govern-a1/`. The separate unvoted critical proposal expired; see `B-critical-expiry-RESULT.md`. The network is stopped.

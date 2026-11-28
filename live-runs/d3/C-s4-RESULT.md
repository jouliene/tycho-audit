# Part C S4: fee burning and recovery

**Result: PASS.** Release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho and all four sibling repositories at `audited/v1.0.0-rc2`.

On `d3-rc2-kill-a1`, the config master set p3 to the giver's masterchain address (effective by MC 767), then p5 to a full 1/1 fee-burn fraction (effective by MC 771). A fee-paying 10-token transfer to `0:3333…3333` completed with source and destination transaction hashes and destination balance 10. At MC 777, shard fees including the 1,000,000,000 creation reward were 1,006,666,718; 6,666,718 shard fees and 10,000,194 masterchain fees burned. The fee pool stayed zero, and global balance changed by 2,683,333,088 nanotokens. All eight value-flow, fee, and global-balance equations passed for consecutive MC 776–777 (`C-s4-two-block-flow.json`, `C-s4-equations.json`).

After the transfer, 21 samples over 300 seconds yielded 84/84 healthy status queries, common MC 783→869, and 925 common stored block keys matching among all five then-running nodes. The four validators were stopped and restarted; nine samples over 120 seconds yielded 36/36 healthy queries and MC 878→912. All 971 common stored keys matched after restart. The scenario was stopped with no remaining `tycho` process. Full logs and databases remain under `<server-workdir>/net/d3-rc2-kill-a1/`.

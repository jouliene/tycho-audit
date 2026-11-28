# Part B: critical master-key-removal proposal expiry

**Result: PASS without executing the removal.** Frozen release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho and all four sibling repositories are at `audited/v1.0.0-rc2` in the user-designated workspace.

On `d3-rc2-govern-a1`, `tool bc gen-proposal remove-param -- -999` created proposal `e05652007b815f92c590fce44e6d13eb76b16afdd103591ba688f3cd5be7dc19` with `is_critical=true`. It was delivered to the embedded config contract. `list-proposals` showed `expire_at=1795807790` (2026-11-27 19:29:50 UTC), zero voters and zero wins (`B-proposals-after-critical.json`). No vote was sent for this proposal. After the deadline, `list-proposals` returned an empty object (`B-proposals-after-expiry.json`).

To verify the master key remained usable, it then signed a valid p14 reward change from 1,700,000,000 to 1,700,000,001 nanotokens. The change became effective in key block 285, identically on all four RPC endpoints (`B-p14-after-critical-expiry-all.txt`). All 308 common stored block IDs matched at the final comparison (`B-govern-final-block-comparison.json`). The network was stopped with no remaining `tycho` process. Full logs remain under `<server-workdir>/net/d3-rc2-govern-a1/`.

# Part C S1: full-depth libraries dictionary

**Result: PASS for the full-depth input and restart.** Release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho and all four sibling repositories at `audited/v1.0.0-rc2`.

Run `d3-rc2-kill-a1`: funded the D2 depth-256 address with 10 tokens and submitted the exact hostile BOC (`12c893d9f5fa648ca61eaadc7b87f5d04cdaccc45f9499d3ffe833bfd8f42e80`) through all four RPC endpoints. Each `sendMessage` returned `result:null` with no RPC error. No destination transaction was found; the input was accepted at RPC but not executed. Over 21 samples spanning 300 seconds, all 84 control queries succeeded, all nodes stayed alive, and common MC height advanced 167→252, with no same-height block ID mismatch.

All four validators were then stopped and restarted. They agreed at MC 260 immediately after readiness. Over nine further samples spanning 120 seconds, all 36 control queries succeeded and common MC height advanced 263→297, with no same-height mismatch. A full stored-block comparison found 303 common MC heights, 1–303, and zero mismatching IDs. See `C-s1-depth256-samples.tsv`, `C-s1-restart-samples.tsv` and `C-s1-block-id-comparison.json`. Full logs and RPC responses remain under `<server-workdir>/net/d3-rc2-kill-a1/`.

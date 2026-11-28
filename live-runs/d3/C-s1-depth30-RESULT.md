# Part C S1: bounded libraries dictionary

**Result: PASS for the bounded-depth input.** Release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho and all four sibling repositories at `audited/v1.0.0-rc2`.

Run `d3-rc2-kill-a1`: funded the D2 depth-30 contract address with 10 tokens and submitted the exact depth-30 external BOC (`6c6167afef3c25913f856824286d45cfd399be1eaf809502e69ae928f71d5aff`) through all four RPC endpoints. Each `sendMessage` returned `result:null` with no RPC error. No destination transaction was found; the input was accepted at RPC but not executed. Over 21 samples spanning 300 seconds, all 84 control queries succeeded, all four node processes remained alive, and common MC height advanced 61→147. There was no differing block ID among nodes sampled at the same height. See `C-s1-depth30-samples.tsv`; server logs and RPC responses remain under `<server-workdir>/net/d3-rc2-kill-a1/`.

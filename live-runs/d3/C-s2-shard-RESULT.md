# Part C S2: variable-length masterchain destination from shard

**Result: PASS for the shard-source variant.** Release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho and all four sibling repositories at `audited/v1.0.0-rc2`.

On `d3-rc2-kill-a1`, funded shard address `0:95c14b…` with 10 tokens and sent D2's exact 8-bit masterchain `addr_var` input (`d28447f36f8a9538b25a46356f7cda21e9ce3049552e426179a690c03dc49880`) through all four RPCs. Every send returned no RPC error. `getDstTransaction` found the destination transaction. Its action phase ended with result code 36, `aborted=true`, zero outgoing messages, and the account remained Active; see `C-s2-shard-transaction.json`.

Over 21 samples spanning 300 seconds, all 84 status queries succeeded, all four processes remained alive, and common MC height advanced 323→408 with no same-height block ID mismatch. A complete stored-block comparison found 437 common keys (411 MC, 26 shard), zero mismatches. See `C-s2-shard-samples.tsv` and `C-s2-shard-block-comparison.json`. Full node and send logs remain under `<server-workdir>/net/d3-rc2-kill-a1/`.

# Part E large-state deployment checkpoint

The fresh four-validator RC2 network `d3-rc2-large-e1-a1`
(`global_id=-20261136`) reached common MC3 before deployment. The separate
`d3-large-state` generator deployed a base-workchain contract and submitted
16 growth messages, each carrying a 4,000-cell tree. All 17 destination
transactions (init plus growth) were included and decoded as non-aborted;
their hashes and logical times are in `E-growth-checks.tsv`.

The generator's offline plan (`E-live-plan.json`) reports 64,018 unique
persistent data cells and 64,020 cells including code and wrapper. These are
**planned** values; the on-chain account `storage_used` check and throughput
measurement are still pending. The live network remains active for those
measurements and must be stopped after E1–E3.

Frozen RC2 node binary SHA-256:
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
Separate test-generator SHA-256:
`21ab88d30991b7ee8c0b995dfbf41c11ff706c51ac3ed85aed48058fb7a82c2f`.

Full server evidence and all four node logs remain under
`<server-workdir>/net/d3-rc2-large-e1-a1/`.

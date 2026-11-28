# D5: 60-minute four-validator soak

**PASS for the requested liveness, transfers, sampling, and agreement gates.**
Run `d3-rc2-d5-soak-a1`, global ID `-20261207`, used the frozen RC2 binary
SHA-256 `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
All 60 periodic fee-paying transfers returned source and destination
transaction hashes. The 244 status samples (four nodes at minutes 0–60) and
52 RSS samples (four nodes every five minutes) were complete. Every validator
advanced from MC 6 to MC 1021, an increase of 1,015 masterchain blocks in
60 minutes. The final comparison found 1,065 common stored block keys:
1,005 masterchain and 60 shard, with zero mismatched IDs.

Sequential status sampling at minute 34 saw node 1 at MC 580 and nodes 2–4
at MC 581. At minute 35 all four held the same MC 597 ID. No equal-height
block-ID disagreement occurred in any sampled minute.

| Node | RSS start KiB | RSS end KiB | Increase KiB | Sampled peak KiB |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 118,316 | 166,948 | 48,632 | 171,288 |
| 2 | 122,080 | 167,452 | 45,372 | 171,848 |
| 3 | 123,496 | 169,468 | 45,972 | 169,468 |
| 4 | 120,820 | 171,332 | 50,512 | 172,196 |

The repeated `WARN` lines included `Next anchor is unknown, waiting` for
the shard collator (3,001 on each node) and masterchain collator (2,386,
2,431, 2,397, 2,444 on nodes 1–4). The full journals also had ten
`ERROR ... failed to commit blocks batch: not initialized` slasher messages
per node, one near each MC 101, 201, …, 1001; nodes 2–4 had five startup
`ERROR ... failed to preload archive request failed with code: 2 mc_seqno=1`
messages each. These errors did not coincide with loss of block progress or
the final agreement gate, but they are retained as operational findings. The
other repeated warning patterns are in the per-node files.

Compact evidence is at `D-evidence/d3-rc2-d5-soak-a1/d5-soak/`:
`soak-heights.tsv`, `soak-rss.tsv`, `soak-transfers.tsv`, four normalized
warning lists, `soak-journal-errors.txt`, the final `compare-soak.json`,
statuses, and the PASS outcome. Full journals, stdout and databases remain
on the server at `<server-workdir>/net/d3-rc2-d5-soak-a1/`; the full logs were
also copied to `part-d/d5-soak/logs-success/`. The harness stopped the run,
and no Tycho process remained. The handoff embeds all 61 height rows and
13 RSS rows as plain tables.

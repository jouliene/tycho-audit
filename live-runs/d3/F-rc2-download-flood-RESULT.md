# F: download-flood injector against three frozen RC2 validators

**PASS for 15-minute honest-node liveness, progress, memory and agreement.**
Run `d3-f-rc2-download-flood-a1`, global ID `-20263005`, used honest RC2
binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`
and separate test-only Byzantine binary SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
All three honest nodes held a common MC 3 at minute 0 and common MC 257 at
minute 15; their consensus-round counters each advanced 2,992. Every minute
sample and the final agreement check passed. No honest moderator journal
recorded a ban or other event beyond `NodeStarted`.

The injector's download-query dispatcher count rose from **1,111,270** at
minute 0 to **83,509,289** at minute 15, an increase of 82,398,019
(approximately 91,553 queries/s over the 900-second window). This is a
high-rate query flood with the test binary's ten concurrent requests per
iteration. All 48 sampled `tycho_mempool_point_payload_bytes` values were
zero. The mode therefore does **not** exercise RY1 E3's 768 KiB response
size or prove a 2 MiB/s per-peer byte cap. Per-peer outbound bytes were not
available from permitted telemetry.

| Honest node | RSS start→end KiB | Sampled peak KiB | Fitted RSS slope KiB/min | Mean CPU (% of one core) |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 125,204→161,752 | 161,752 | +1,273 | 148.3 |
| 2 | 125,764→153,412 | 161,812 | +1,199 | 114.6 |
| 3 | 125,400→156,264 | 163,848 | +1,094 | 116.8 |

The minutes 5–15 RSS slopes were +256, −410 and −361 KiB/min; the whole-run
slope includes startup allocation. The high CPU is a measured cost even
though block production stayed live. The local evidence directory
`F-evidence/d3-f-rc2-download-flood-a1/` has complete minute series, CPU and
injector counters, metrics, moderator journals, analysis JSON and final
agreement. Full four-node logs and databases remain on the server under
`<server-workdir>/net/d3-f-rc2-download-flood-a1/`. The network stopped with
zero Tycho processes. The paired RC1 comparison is reported separately.

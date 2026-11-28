# F: download-flood paired RC2/RC1 comparison

Both 15-minute networks **PASSed honest-node liveness and final agreement**.
The test-only Byzantine binary SHA-256 was
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
Honest RC2 SHA-256 was
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`;
honest RC1 comparison SHA-256 was
`95b81401dbd5d62857e184581d6a96ff98c2a5c3150686e68abbbb8235e94aba`.

| Honest build | Run | Common MC start→end | Injector download queries in minutes 0–15 | Mean honest RSS increase KiB | Mean fitted RSS slope KiB/min | Mean CPU (% one core) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| RC2 | `d3-f-rc2-download-flood-a1` | 3→257 | 82,398,019 | 31,687 | +1,189 | 126.6 |
| RC1 | `d3-f-rc1-download-flood-a1` | 4→258 | 64,717,061 | 29,148 | +1,293 | 130.0 |

The first minute sample already followed about one million test-node
download queries in each run; the table counts only subsequent queries.
Both honest groups advanced 254 masterchain blocks during the 15-minute
window. Every minute sample was complete and all three honest nodes agreed
at the end. Neither group recorded a moderator ban. Fitted RSS slopes for
minutes 5–15 were +256/−410/−361 KiB/min for RC2 and −163/−17/−455 KiB/min
for RC1, supporting a plateau after startup in this window.

The injector completed about 27% more queries against RC2 than RC1. CPU and
memory values are therefore compared alongside their actual request counts;
the data do not isolate a causal efficiency difference. All sampled point
payload metrics were **0 bytes** in both runs. These results test a high-rate
small-point Download query flood. They do not reproduce RY1 E3's 768 KiB
point responses or establish the fixed 2 MiB/s per-peer outbound-byte limit,
because per-peer byte counters were unavailable through permitted telemetry.

The RC2 single-run details are in `F-rc2-download-flood-RESULT.md`. Compact
minute data, CPU, injector counters, metrics, moderator journals and final
agreement are at `F-evidence/d3-f-{rc2,rc1}-download-flood-a1/`; full
four-node logs and databases remain under matching server
`<server-workdir>/net/` directories. Both networks stopped with zero Tycho
processes remaining.

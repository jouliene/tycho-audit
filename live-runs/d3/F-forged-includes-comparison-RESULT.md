# F: forged-includes paired RC2/RC1 comparison

Both 15-minute networks **PASSed liveness and final agreement**. The test-only
Byzantine binary was the same in each run, SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
Honest RC2 binary SHA-256 was
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`;
honest RC1 comparison SHA-256 was
`95b81401dbd5d62857e184581d6a96ff98c2a5c3150686e68abbbb8235e94aba`.

| Honest build | Run | Common MC start→end | Mean RSS increase KiB | Mean fitted RSS slope KiB/min | Honest journal result |
| --- | --- | ---: | ---: | ---: | --- |
| RC2 | `d3-f-rc2-forged-includes-a1` | 4→232 | 11,121 | +637 | Five `InvalidPoint` and five bans per node |
| RC1 | `d3-f-rc1-forged-includes-a1` | 3→231 | 25,397 | +1,221 | Five `InvalidPoint` and five bans per node |

Both runs' test-node broadcast dispatcher counters were already 81 at the
first minute sample and stayed 81 through minute 15. This is an early
crafted-point burst followed by rejection and banning, rather than sustained
unbanned pressure. All three honest nodes in each run continued producing
blocks and had no status sample failures. The fitted minutes 5–15 RSS slopes
were −210, −576, −398 KiB/min for RC2 and +619, +191, +112 KiB/min for RC1.
The separate genesis histories and short observation do not establish a
causal memory advantage for this mode; the decisive observation is that both
versions rejected and banned the injector and stayed live.

`F-rc2-forged-includes-RESULT.md` details the fixed-build run. Compact
minute series, CPU, injector counters, metrics, moderator journals and final
agreement are in `F-evidence/d3-f-{rc2,rc1}-forged-includes-a1/`. Full
four-node logs and databases remain on the server under the corresponding
`<server-workdir>/net/` run directories. Both networks stopped with zero Tycho
processes left.

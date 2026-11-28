# F: forged-witness paired RC2/RC1 comparison

Both 15-minute networks **PASSed honest-node liveness and final agreement**.
The test-only Byzantine binary SHA-256 was
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
Honest RC2 SHA-256 was
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`;
honest RC1 comparison SHA-256 was
`95b81401dbd5d62857e184581d6a96ff98c2a5c3150686e68abbbb8235e94aba`.

| Honest build | Run | Common MC start→end | Mean RSS increase KiB | Mean whole-run RSS slope KiB/min | Honest journal result |
| --- | --- | ---: | ---: | ---: | --- |
| RC2 | `d3-f-rc2-forged-witness-a1` | 3→231 | 12,395 | +1,574 | Ten `InvalidPoint` and ten bans per node |
| RC1 | `d3-f-rc1-forged-witness-a1` | 3→229 | 25,772 | +1,319 | Ten `InvalidPoint` and ten bans per node |

Both test-node broadcast dispatcher counters were 81 at the first minute
sample and did not advance thereafter. The attacker was rejected and banned
early in both versions; neither run reproduced a sustained unbanned
forged-witness capture. In the RC2 journal the rejection reasons were mostly
skipped rounds, plus missing dependencies and one anchor-trigger destination
failure, with no directly identified witness-specific rejection. The same
major categories appeared in RC1. Honest consensus rounds and masterchain
blocks continued throughout each run.

The 15-minute RSS series do not establish flat memory: fitted minutes 5–15
slopes were +1,871/+2,364/+1,603 KiB/min for RC2 and
+347/+633/+411 KiB/min for RC1. Since the injection ended near startup and
the networks had different genesis histories, these slopes cannot be
attributed to sustained witness forgery or compared causally as a fix effect.
No explosive growth or process loss was observed in either window.

The RC2 single-run details are in `F-rc2-forged-witness-RESULT.md`. Compact
minute series, CPU, injector counters, moderator journals and final agreement
are in `F-evidence/d3-f-{rc2,rc1}-forged-witness-a1/`; full four-node logs
and databases remain under the matching server `<server-workdir>/net/` run
directories. Both networks stopped with zero Tycho processes.

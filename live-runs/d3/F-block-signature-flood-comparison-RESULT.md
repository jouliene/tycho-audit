# F: signature-exchange flood, paired RC2/RC1 comparison

**PASS for liveness and agreement in both 15-minute runs.** Three honest
validators per run faced the same test-only `block-signature-flood` injector.
Honest RC2 binary SHA-256 was
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`;
honest RC1 binary SHA-256 was
`95b81401dbd5d62857e184581d6a96ff98c2a5c3150686e68abbbb8235e94aba`;
the separate test-only binary SHA-256 was
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
The RC2/RC1 run names were `d3-f-rc2-block-signature-flood-a1` and
`d3-f-rc1-block-signature-flood-a1`, with network IDs `-20263006` and
`-20263016`.

| Honest build | Common MC first→last | Invalid-signature checks, three nodes | Mean CPU, three nodes (% of one core) | Receive-signature summed time, three nodes | Mean RSS start→end increase |
| --- | ---: | ---: | ---: | ---: | ---: |
| RC2 | 3→257 | 1,021 | 5.356 | 38.793 s | +28,801 KiB |
| RC1 | 3→257 | 13,802 | 6.070 | 40.859 s | +30,867 KiB |

Both sets of honest nodes advanced about 2,989 consensus rounds, produced
the same final MC block ID within each run, and showed no moderator ban
events. All 48 status samples succeeded in each run. The invalid-signature
counter rose **13.5×** as much on RC1. RC1's mean CPU was 0.714 percentage
points higher, while block progress was equal. This is consistent with the
RC2 per-peer signature-query rate limit reducing checks, but the live data
do not directly count pre-verification drops or prove the 64/s limit was
saturated. The aggregate receive-signature timing includes honest traffic;
it is not an attacker-only signing-latency measure. CPU and RSS also include
normal startup and block processing, so the small differences are not a
controlled measurement of the limit's isolated cost.

RC2 whole-run RSS slopes were +925/+971/+1,166 KiB/min; RC1 slopes were
+1,263/+891/+1,277 KiB/min. Neither 15-minute window proves flat memory,
though neither showed runaway growth. `f-signature-summary.py` reproduces
the metric deltas. Compact evidence, raw per-minute metrics, CPU, RSS,
heights, journals and agreement are in
`F-evidence/d3-f-{rc2,rc1}-block-signature-flood-a1/`;
full four-node logs and databases remain under the matching server
`<server-workdir>/net/` paths. Both networks stopped with zero Tycho processes.

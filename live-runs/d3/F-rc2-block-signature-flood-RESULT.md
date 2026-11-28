# F: signature-exchange flood against three frozen RC2 validators

**PASS for 15-minute liveness and agreement; the live counter rate does not
establish saturation of the 64-query/s peer limit.** Run
`d3-f-rc2-block-signature-flood-a1`, global ID `-20263006`, used honest RC2
binary SHA-256 `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`
and test-only Byzantine binary SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
All three honest nodes advanced from common MC 3 to common MC 257, with identical
final block IDs; consensus rounds rose by 2,989/2,989/2,990. All 48 minute/node
status samples succeeded. No moderator bans occurred in the persistent journals.

| Honest node | Invalid-signature counter delta | Receive-signature count delta | Receive-signature summed time | Mean CPU (% of one core) | RSS start→end (KiB) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 464 | 619 | 14.485 s | 5.467 | 119,856→149,692 |
| 2 | 394 | 569 | 12.129 s | 5.090 | 118,876→148,232 |
| 3 | 163 | 547 | 12.179 s | 5.511 | 124,704→151,916 |

The `invalid_signatures_in_total` increases show that crafted signatures
reached verification. Their total delta was 1,021 across three nodes, averaging
less than one invalid signature per node per second over the window. The
counter does not expose the number of queries dropped before verification;
therefore this run does not prove the release's 64/s cap under saturation.
Mean CPU remained about 5–6% of one core. The receive-signature timing sums
include honest traffic and cannot be assigned solely to the attacker.
Whole-run RSS slopes were +925/+971/+1,166 KiB/min; short-term flatness is
not proven. The RC1 paired comparison will assess the relative cost.

The per-minute raw metrics, CPU, heights, RSS, moderator journals, agreement,
and `f-signature-summary.py` inputs are in
`F-evidence/d3-f-rc2-block-signature-flood-a1/`. Full logs and databases
remain under server `<server-workdir>/net/d3-f-rc2-block-signature-flood-a1/`.
The network stopped with zero Tycho processes.

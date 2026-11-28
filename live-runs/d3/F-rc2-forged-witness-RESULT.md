# F: forged-witness injector against three frozen RC2 validators

**PASS for 15-minute honest-node liveness and final agreement; sustained
capture was not reached.** Run `d3-f-rc2-forged-witness-a1`, global ID
`-20263003`, used honest RC2 binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`
and test-only Byzantine binary SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
All three honest nodes advanced from common MC 3 to common MC 231 and their
consensus-round counters each advanced 2,981. Every minute status sample
and final agreement check succeeded.

The test node's broadcast dispatcher count was already 81 at minute 0 and
remained 81 through minute 15. Each honest persistent moderator journal
recorded **ten `InvalidPoint` events and ten bans** against the test peer
`36a30ae567ba1181a1b8632d51b6219984e8eab7272a26a636e2491648344485`.
Node 1's event messages identified seven skipped-round failures, two missing
dependencies and one anchor-trigger destination failure. None directly
identified a witness-specific validation outcome. This mode therefore
delivered an early crafted-point burst, but did not create sustained
unbanned forged-witness pressure or the review's one-round capture variant.

RSS was 141,724→155,532, 135,712→152,432 and 137,236→143,892 KiB on
nodes 1–3. Whole-run fitted slopes were +1,451, +1,620 and +1,652 KiB/min;
minutes 5–15 slopes were +1,871, +2,364 and +1,603 KiB/min. This positive
short-window trend does not establish flat memory, even though no runaway
growth or liveness stall appeared before the 15-minute stop. It follows an
early ban, so it cannot be attributed to continued Byzantine input.

Compact evidence is at `F-evidence/d3-f-rc2-forged-witness-a1/`, including
minute samples, CPU, injector counters, metrics, moderator journals,
analysis JSON and final agreement. Full four-node logs and databases remain
on the server under `<server-workdir>/net/d3-f-rc2-forged-witness-a1/`.
The network stopped with zero Tycho processes. The paired RC1 comparison is
reported separately.

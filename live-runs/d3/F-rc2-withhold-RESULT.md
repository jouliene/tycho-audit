# F: withhold mode against three frozen RC2 validators

**PASS for 15-minute honest-node liveness and agreement; sustained attack
pressure was not reached.** Run `d3-f-rc2-withhold-a1`, global ID
`-20263004`, used honest RC2 binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`
and test-only Byzantine binary SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
All three honest nodes moved from common MC 3 to common MC 230 with matching
final block IDs and consensus-round deltas 2,987/2,988/2,988. All 48
minute/node status samples succeeded.

The injector's broadcast dispatcher count was 84 at minute 0 and remained
84 through minute 15. Each honest node's persistent moderator journal
contained nine `InvalidPoint` events and nine bans of the test peer, mostly
for skipped-round points, from the initial burst. The stdout-derived ban
counters stayed zero, demonstrating why the persistent journal is decisive
for this mode. With the test peer banned early, the run establishes liveness
of the three honest validators under an early malformed burst and continued
withholding, not sustained unbanned crafted-point pressure.

RSS start→end values were 137,648→154,932, 139,280→161,832 and
132,328→151,632 KiB. Whole-run slopes were +1,000/+1,670/+1,047 KiB/min,
so a flat-memory claim is not established by this 15-minute window.
Minute heights, rounds, RSS, CPU, raw download/filter metrics, injector
counters, persisted moderator journals, and final agreement are in
`F-evidence/d3-f-rc2-withhold-a1/`. Full four-node logs and databases remain
under server `<server-workdir>/net/d3-f-rc2-withhold-a1/`. The network stopped
with zero Tycho processes.

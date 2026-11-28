# F: forged-includes injector against three frozen RC2 validators

**PASS for 15-minute honest-node liveness, progress, memory and agreement.**
Run `d3-f-rc2-forged-includes-a1`, global ID `-20263002`, used honest RC2
binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`
and separate test-only Byzantine binary SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
All three honest nodes advanced from common MC 4 to common MC 232, with
consensus rounds increasing by 2,988–2,990 and no failed status samples.
Their start/end RSS was 135,924→147,256, 135,848→148,064 and
137,380→147,196 KiB; fitted whole-run slopes were +718, +636 and
+557 KiB/min. Mean CPU was 1.16% of one core per honest node.

The test node's broadcast dispatcher counter was 81 at the first minute
sample and remained 81 thereafter. Its own normal point broadcasts are
suppressed in this mode, so this count is evidence of an early crafted-point
burst, but the monitor started after initial four-node agreement and cannot
time or count the burst from a zero baseline. Each honest persistent
moderator journal recorded five `InvalidPoint` events and five `Banned`
events against the test node's peer ID
`05e8ccebe497dcccd2b35cc1910aacf3509fb45513f573d38c0f3872bae8648c`.
The latest bans were until 2026-11-28T23:29:57Z, about one day after the
attack. The honest download-task counters stayed at 81, 82 and 81 after
the initial sample. The injector thus exercised rejection and banning early;
the remainder of the 15-minute window measured survival after the ban, not
sustained unbanned forged-includes load.

The local evidence directory `F-evidence/d3-f-rc2-forged-includes-a1/`
contains complete minute samples, CPU and injector counters, persisted
moderator journals, metrics, analysis JSON and final agreement. Full four-node
stdout/journals and databases remain on the server under
`<server-workdir>/net/d3-f-rc2-forged-includes-a1/`. The network stopped with
zero Tycho processes. The paired RC1 comparison is reported separately.

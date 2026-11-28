# F: isolated 1,800-second honest-validator pause under download flood

**PASS for block catch-up, continued own-point production, final agreement
and absence of honest-peer bans in this fresh 45-minute run.** Run
`d3-f-rc2-download-flood-lag1800-a1`, global ID `-20263023`, used honest
RC2 binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`
and separate test-only Byzantine binary SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.

Node 1 received `SIGSTOP` at 03:27:06 UTC and `SIGCONT` at 03:57:07 UTC.
The 30-minute checkpoint had surviving nodes 2–3 at common MC466 and
anchor 6057. Immediately after resume, node 1 was at MC20 versus peer
MC480; by +5 s both were at MC481. Node 1 had produced point round 243
just before stopping, point round 244 at 03:57:07.456 after resume, and
continued through round 9065 at 04:11:23. Nodes 2–3 reached own rounds
9066/9066. At minute 45 all three had MC716 and anchor 9005; the final
same-block-ID check found MC721 on all three. No restart was needed.

Node 1's persistent moderator journal had three `BadQuery` events for
far-future points, attributable to honest nodes 2 and 3 and the test
node. It had **no `QueryLimitReached` event or ban**; nodes 2–3 also had
no ban events. This differs from the separate 120-second-only run, in
which node 1 banned both honest peers upon resume. The first exact peer
inclusion of node 1's resumed point is not exposed by the compact
telemetry; continuing own-point production, aligned anchor rounds and
final common block ID are the available consensus-rejoin evidence.

The test node's download-query dispatcher count rose from 1,200,075 at
minute 0 to 84,664,136 at minute 45. During the stopped interval it
rose only 5,918 from minute 1 to 30 (~204/minute), apparently waiting on
the unresponsive peer. From minute 31 to 45 it rose 77,246,206, restoring
high-rate pressure after node 1 resumed. Thus the network was under
active flood during recovery and post-recovery observation, while the
30-minute stopped interval itself had little delivered attack traffic.

The minute/node series is structurally complete; its measurement flag is
false because planned status RPCs to the stopped process timed out.
Compact samples, CPU, download and broadcast metrics, lag/rejoin timing,
point-log excerpts, moderator journals, peer-ban audit and final agreement
are in `F-evidence/d3-f-rc2-download-flood-lag1800-a1/`. Live checkpoints
at 10/15/20/25/30/35/40 minutes are separately committed under
`F-lag1800-live-*`. Full logs from all four nodes and databases remain
on the server under
`<server-workdir>/net/d3-f-rc2-download-flood-lag1800-a1/`.
The network stopped with zero Tycho processes.

# F: isolated 120-second honest-validator pause under download flood

**FAIL: the recovering RC2 validator banned both honest peers for
`QueryLimitReached`, although block sync and local point production
recovered.** Run `d3-f-rc2-download-flood-lag120-a1`, global ID
`-20263022`, used honest RC2 binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`
and test-only Byzantine binary SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.

Node 1 was `SIGSTOP`ed at 03:08:15 UTC and `SIGCONT`ed at 03:10:15 UTC.
At resume its MC was 20 versus peer 49; by +5 s both were MC50. Node 1
produced point round 241 at 03:10:15.238, and after catch-up continued to
round 3070 at 03:22:29; nodes 2–3 ended at round 3071/3070. The final
MC233 block ID matched across all three honest nodes and their anchor
rounds ended at 3013. The injector's download-query dispatcher count
rose to 65,055,004 by minute 15, so the flood remained active.

The node-1 persistent moderator journal nevertheless records two
`QueryLimitReached` events and two ~24-hour bans **against honest nodes
2 and 3** at 03:10:15.434 and 03:10:15.545 UTC, within 0.55 s of
resume. The peer IDs are mapped from the `NodeStarted` entries of nodes
2 and 3 in `honest-peer-ban-evidence.tsv`. No such events appeared in
the journals of nodes 2–3. The stdout-derived ban counter was zero,
so relying on it alone would miss this finding. The journal also has
`BadQuery` events for a far-future point attributed to node 3 and one
to the test peer; no FarFuture ban of an honest peer was recorded.

The runner's `PASS` only covers process survival, MC catch-up and final
block agreement. This manual verdict is FAIL because a lagging honest
validator banned both honest peers. The run refines the earlier sequential
10/120/1,800-second result: the 120-second pause alone reproduced the
honest-peer moderation failure, but **did not reproduce permanent local
point-production loss**. The first exact peer inclusion of node 1's
new point is not exposed by the compact telemetry; the continuing
own-point logs and aligned anchor/MC are the available evidence.

Two planned node-1 status RPCs timed out during `SIGSTOP`; the sample
series is structurally complete and final agreement succeeded, while
the analyzer marks measurement completeness false for those expected
timeouts. Compact minute samples, lag events, rejoin timing, point-log
excerpts, peer-role mapping, moderator journals and final agreement are
in `F-evidence/d3-f-rc2-download-flood-lag120-a1/`. Full logs from all
four nodes and databases remain on server under
`<server-workdir>/net/d3-f-rc2-download-flood-lag120-a1/`. The scenario
stopped with zero Tycho processes.

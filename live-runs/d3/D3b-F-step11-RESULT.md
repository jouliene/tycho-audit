# D3b step 11 — recovery of a validator stalled by false 24-hour bans

**Result: restart alone does not recover; `node mempool unban` of the banned
honest peers recovers without a restart, first own point 1.9 s after the
unban.** Nothing was needed on the peers' side: no peer had banned node 1.

## Setup and limits

Network: the persisted D3 network `d3-f-rc2-download-flood-lag-a1`
(nodes 1–3 rc2, SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`; node 4
the test-only `d3-byz` binary in `download-flood` mode, SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`).
Harness: `d3b-recovery.sh` (staged as `net/d3-f/d3b-recovery.sh`), output
`<server-workdir>/scratch/d3b-f-recovery-a1/` on the server.

Limits, stated honestly:

- The misbehaving `download-flood` node was present throughout, as in the
  original D3 run. It was the third peer banned by node 1, and that ban was
  left in place deliberately.
- The stall being repaired followed three pauses (10, 120 and 1,800 s) on
  the original D3 run, not one clean pause. The bans were created then, at
  2026-11-28 00:38:06 UTC, by `QueryLimitReached` (`Broadcast queries limit
  reached`) against honest node 2 (`42fc1f57…`), the test node 4
  (`5a114c27…`) and honest node 3 (`2cc9b256…`), each until
  2026-11-29 00:38:06 UTC.
- In the clean four-honest-validator runs of steps 9–10, a 10 s pause
  banned only one honest peer, and the resumed node kept producing points
  (three of four is enough for its broadcasts). A stall needs bans on
  enough peers to break the node's own quorum. A repeat of this recovery
  on a clean network would therefore only show that one ban persists, not
  a stall. It was not run: the experiment below already answers (a) and
  (b) directly.

## Timeline (UTC, 2026-11-28)

| Time | Event | Node 1 last own point | Node 1 anchor | Peers' anchor |
| --- | --- | ---: | ---: | ---: |
| 04:54:3x | nodes 2–4 started on their existing databases | — | — | — |
| 04:55:08 | node 1 started (journal `NodeStarted`) | — | — | — |
| 04:55:23 | first sample: `dump-bans` on node 1 lists all three bans restored from the journal | 241 (00:38:05) | NA | 9189 |
| 04:57:28 | after 120 s: node 1 engine round 9570 vs peers 9600; no own point; no anchor metric | 241 | NA | 9597 |
| 04:57:29–30 | **restart only**: `SIGTERM` to node 1, start on the same database | — | — | — |
| 04:57:31 | node 1 `NodeStarted` in journal | — | — | — |
| 04:58:21 | `dump-bans` again lists the same three bans | 241 | NA | 9769 |
| 04:59:54 | after 120 s: engine round 10070 vs peers 10083; still no own point | 241 | NA | 10077–10081 |
| 04:59:55 | `node mempool unban --peer-id 42fc1f57…`, then `… 2cc9b256…` on node 1 (journal `Unbanned`, `ban removed manual`) | — | — | — |
| 04:59:56.871 | first own point after the unban, round 10088 | 10088 | — | — |
| 05:00:11 | next sample: anchor present and equal to peers | 10137 | 10133 | 10133 |
| 05:03:00 | after 180 s: node 1 equal to peers | 10695 | 10693 | 10693 |

Node 1 logged 609 `produced point` lines in the hours 04–05 UTC, all after
04:59:56.871; none between its boot at 04:55 and the unban. There were zero
`query limit reached` lines on any of the four nodes in these hours.
Masterchain height and block ID matched the peers within one block
throughout the stalled period (for example MC743 at 04:57:28), which is
again why height alone is not a health signal.

## Answers

(a) **Restart only: does not recover.** Bans are persisted in the
moderator journal and restored at boot; `dump-bans` showed all three on
node 1's first sample after each of the two boots. The node synchronised
blocks but produced no own point and reported no anchor for 120 s after the
restart (and for 140 s after the first boot before it).

(b) **Manual unban without restart: recovers.** After unbanning the two
honest peers, the node produced its own point 1.9 s later and its anchor
equalled the peers' at the next sample (16 s). It stayed in step for the
remaining 180 s. The test node's ban remained, which is harmless.

(c) **Peers' side: nothing.** `dump-bans` on nodes 2, 3 and 4 was empty at
every sample and at the end; the frozen node is banned by nobody.

Working command sequence (on the stalled validator only, no restart):

```bash
tycho node mempool dump-bans --control-socket <node>/control.sock
# for each honest validator peer id in the output:
tycho node mempool unban --peer-id <peer_id> --control-socket <node>/control.sock
# verify: new `produced point` log lines and tycho_mempool_last_anchor_round
# equal to the other validators within ~15 s
```

Each `unban` printed `{}`. The run finished with `exit_code=0 success=1`;
the harness stopped all four nodes (no Tycho process remained) and deleted
the run's node databases; full logs stay on the server under
`<server-workdir>/net/d3-f-rc2-download-flood-lag-a1/` and
`<server-workdir>/scratch/d3b-f-recovery-a1/node[1-4].stdout.log`.

## Evidence

`D3b-F-evidence/d3b-f-recovery-a1/`: `samples.tsv` (every 15 s: PID, MC
height and block ID, engine round, last anchor, last own point for each
node), `restart-node1.tsv`, `unban-commands.tsv`, `unban-output.jsonl`,
`bans-<phase>-node<i>.json` snapshots (restored at 0 and 120 s, restart at
0, 30 and 120 s, unbanned at 0 and 180 s), `final-bans-node<i>.json`,
`journal-node<i>.json` (moderator journal with the original
`QueryLimitReached` bans and the manual `Unbanned` records),
`node1-last-own-point-before-unban.log`,
`node1-first-own-point-after-unban.log`, `binaries.sha256`,
`parameters.txt`, `completion.txt`, `stop.log`.

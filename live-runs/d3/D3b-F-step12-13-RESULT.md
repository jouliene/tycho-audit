# D3b steps 12–13 — short-ban configuration and two validators frozen at once

Harness `d3b-ban-run.sh` (staged as `net/d3-f/d3b-ban-run.sh`) on fresh
four-validator rc2 networks (default mode, no elections; rc2 SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`, test-only
node SHA-256 `b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`).
`prepare-network.sh` applies `D3_CONFIG_JQ` to every node config before the
first start. Samples every 15 s: MC height, engine round, last anchor, last
own point, RSS, `node mempool dump-bans` per node; filtered metrics in
`metrics.tsv`; journals and `query limit reached` lines at the end.

## Step 12 — configuration fragment

The ban table is `mempool.bans` in the node config (`FullMempoolConfig`
flattens `ModeratorConfig`, `cli/src/node/config.rs:170,263-270`;
`consensus/src/moderator/config.rs:10-18`). It must list **every** event
tag (`BanConfig::validate`, `config.rs:101-118`), each duration must be
strictly greater than one minute and less than four years
(`config.rs:160-173`, so "1m" is rejected; 2 minutes is the shortest
round value), and `mempool.journal.ttl` (default 30 days) must cover the
longest ban (`config.rs:33-44`). Fragment used, exactly as applied with jq
to all four configs (`config1-mempool.json` shows the result):

```json
"mempool": {"bans": {
  "bad_query": {"duration": "5m"},
  "query_limit_reached": {"duration": "2m"},
  "point_integrity_error": {"duration": "24h"},
  "replaced_point": {"duration": "24h"},
  "ill_formed_point": {"duration": "24h"},
  "invalid_point": {"duration": "24h"},
  "forked_point": {"duration": "30m", "toleration": {"duration": "24h", "count": 3}},
  "evidence_no_inclusion": {"duration": "24h", "toleration": {"duration": "24h", "count": 5}}
}}
```

Only `query_limit_reached` differs from the defaults (24 h → 2 min); the
other values are the defaults from `config.rs:176-216`. All four nodes,
including the test-only node, started with it.

### Run `d3b-f-rc2-shortban-a1` — four honest validators, 10 s freeze

**The first 10 s freeze reproduced the full stall without any misbehaving
node, and the short ban ended it by itself.**

- 08:20:38 UTC `SIGSTOP` node 1; resumed after 10 s (its first log line
  after the gap is 08:20:48.066).
- 08:20:48.380 / .393 / .473: `query limit reached tag=Broadcast` against
  **all three** peers (nodes 2, 4, 3); journal: `QueryLimitReached` →
  `Banned … until 08:22:48.38/.39/.47`.
- While banned: node 1's own last point stayed at round 144 and its anchor
  at 141 while the peers' anchors went from 289 to 485 (samples +15 s … +75 s);
  its MC height followed the peers (22 → 36).
- 08:22:48.38–.47: journal `Unbanned … ban removed` for all three.
  08:22:49.300: first own point after the pause (round 548). Next sample
  (08:22:49.78): anchor 545, equal to the peers within one sample.
- To the end (08:25:22): node 1 own point 1055, anchor 1053 = peers; no
  bans anywhere. Stall length: 2 min 1 s, i.e. the ban duration.

With the default 24 h policy this would have been a 24-hour loss of one of
four validators from one 10-second pause. This run also corrects the step 9
summary ("the more severe loss of own-point production … was not
reproduced in these four clean runs"): it is reproducible on a clean rc2
network; whether one, two or three peers are banned varies from run to
run.

### Run `d3b-f-rc2-shortban-flood-a1` — node 4 = test-only `download-flood`, 12 minutes

- 08:27:16 freeze node 1 for 10 s: no ban on any node.
- 08:28:12 freeze node 2 for 10 s: 08:28:22.91 node 2 → `query limit
  reached tag=Broadcast` against honest node 3; banned until 08:30:22.91;
  journal `Unbanned` at 08:30:22.91. Node 2 kept producing own points
  throughout (one ban does not break its quorum).
- The flood node was **still limited** with the short policy: node 1's
  `tycho_mempool_query_limited_responder{kind="download soft"}` rose from
  799,254 (08:27:16) to 17,765,587 (08:39:00); download responses
  some/none 1,360,559 / 1,240,011. Soft rejections only — the flood node
  was never hard-limited or banned (as in the D3 default-policy runs), so
  the shorter `QueryLimitReached` ban does not weaken how it is handled.
- Memory: node 1 RSS 131,232 KiB at start, maximum 160,428 KiB at
  08:33:08, 153,144 KiB at the end; no upward trend over the last seven
  minutes. Nodes 2–3 similar (≤ 162,640 KiB).
- Blocks: MC9 → MC207 in 12 minutes on all four; final anchors
  2445–2453; stored-ID comparison 221 common keys, 0 mismatches.

### Step 12 answer

With a 2-minute `QueryLimitReached` ban the frozen validator returns to
consensus by itself when the ban expires (first own point 0.8 s after the
expiry), and a `download-flood` node on the same configuration is still
limited (soft rejections, flat memory, blocks continue for 12 minutes).
The configuration mitigation works; its cost is that a peer that really
floods broadcasts is banned for 2 minutes at a time instead of 24 hours.

## Step 13 — two of four validators frozen for 10 s at once

**Blocks stop only while the two are frozen, then continue by themselves;
no ban appeared.** Default ban configuration, no misbehaving node, two
fresh networks:

| Run | Freeze (UTC) | During the freeze | After `SIGCONT` | Bans / `query limit reached` | Final |
| --- | --- | --- | --- | --- | --- |
| `d3b-f-rc2-two-a1` | nodes 1 and 2, 08:40:43–08:40:53 | round 104 → 106 and MC8 → 8 on the two running nodes (no quorum with 2 of 4) | +15 s: all four at MC14, round 155–157, anchor 153, own points 156–157 | none on any node; journals contain only `NodeStarted` | MC61, anchors 709 on all four; 64 common keys, 0 mismatches |
| `d3b-f-rc2-two-a2` | nodes 1 and 2, 08:45:42–08:45:52 | round 130 → 131, MC10 → 11 | +15 s: all four at MC16, round 181–182, anchor 177 | none | MC63, anchors 733; 66 common keys, 0 mismatches |

So the step 11 procedure was not needed. A plausible reading (not
measured): while two of four validators are stopped the other two cannot
finish rounds, so no backlog of broadcasts builds up for the resumed nodes
to receive in one burst; the single-node pause lets three validators run
ahead about 30 rounds (step 9) and that burst trips the limiter. Two runs
are a small sample; the single-node results show the ban is probabilistic.

## Evidence

`D3b-F-evidence/<run>/d3b-ban/` for `d3b-f-rc2-shortban-a1`,
`d3b-f-rc2-shortban-flood-a1`, `d3b-f-rc2-two-a1` and `d3b-f-rc2-two-a2`: `events.tsv`
(signals), `samples.tsv`, `metrics.tsv`, `journal-node<i>.json`,
`query-limit-node<i>.log`, `final-bans-node<i>.json`, `compare-final.json`,
`config-fragment.jq`, `config1-mempool.json`, `binary-sha256.txt`. Full
logs on the server under `<server-workdir>/net/<run>/`; databases deleted.

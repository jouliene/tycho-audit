# D3b step 9 — honest validator pauses without a misbehaving node

Four fresh, isolated four-validator networks used the unmodified rc2 binary
(SHA-256 `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`).
Each network had an empty ban table before node 1 was stopped with `SIGSTOP`.
It was resumed with `SIGCONT` after the stated interval and observed for
150 seconds. All four nodes used the same rc2 binary; there was no test-only
validator or download-flood mode.

| Run | Pause | `Broadcast` hard-limit line on resumed node | Final bans on node 1 | Final bans on nodes 2–4 | Node 1 last own point | Node 1 final anchor / peers |
| --- | ---: | --- | --- | --- | ---: | --- |
| `d3b-f-rc2-p2-a1` | 2 s | 0 | 0 | 0/0/0 | 627 | 625 / 625,625,625 |
| `d3b-f-rc2-p5-a1` | 5 s | 0 | 0 | 0/0/0 | 630 | 625 / 625,625,629 |
| `d3b-f-rc2-p10-a1` | 10 s | 2 at 04:28:49.322 UTC | node 3, 24 h | 0/0/0 | 644 | 637 / 637,637,641 |
| `d3b-f-rc2-p20-a1` | 20 s | 1 at 04:32:40.191 UTC | node 3, 24 h | 0/0/0 | 680 | 677 / 677,677,677 |

The 10-second run resumed at 04:28:48 UTC. Its two hard-limit log lines
appeared about 1.3 seconds later and named peer `487a0d72…`; node 3's
`NodeStarted` journal record maps that ID to honest node 3. The 20-second
run resumed at 04:32:39 UTC, then logged the hard limit about 1.2 seconds
later against peer `a8bbe94f…`, again its honest node 3. The ban tables
give a 24-hour interval in both cases. No other node banned the resumed
validator, and the resumed validator continued producing its own points.
The shared block height and block IDs in `d3b-samples.tsv` are secondary
signals; the own-point logs and anchor rounds are the consensus evidence.

**Shortest observed triggering pause: 10 seconds** among the four durations
tested once each. This is an observation, not a deterministic threshold.
It establishes that a misbehaving node is not necessary for the false
honest-peer ban, while the more severe loss of own-point production from
the earlier flood run was not reproduced in these four clean runs.

Compact raw evidence is in `D3b-F-evidence/<run>/`: signal timestamps,
time-series status and metrics, `dump-bans` before and at 0/15/30/60/90/
120/150 seconds, persisted journal events with peer IDs, exact hard-limit
log lines, last own-point log lines, and binary hash. The run harness is
`d3b-freeze-run.sh`. Full node logs remain on the server at
`<server-workdir>/net/<run>/node[1-4].log.*`. All four runs finished with
zero Tycho processes. Their node database directories were deleted; logs
and compact evidence were retained.

Code mechanism: `consensus/src/intercom/core/bcast_rate_limit.rs:40-49`
counts a peer's arriving broadcast queries against one receiver bucket;
lines 142-151 set a window of `min_sign_attempts × broadcast_retry_millis`,
with `2 × min_sign_attempts` normal tokens and the same number of soft
rejections. `consensus/src/intercom/core/query/token_bucket.rs:23-32`
makes the next request a hard error. `consensus/src/intercom/core/responder.rs:174-194`
reports `QueryLimitReached`; `consensus/src/moderator/config.rs:191-200`
sets an immediate 24-hour ban. The timing after `SIGCONT` is consistent
with queued queries arriving in a burst, but this run did not measure
the network receive queue and does not prove that part of the explanation.

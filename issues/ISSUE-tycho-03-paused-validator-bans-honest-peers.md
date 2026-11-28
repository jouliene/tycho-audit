# A validator resumed after a ~10 s process pause bans honest peers for 24 hours and can stop producing points

## Summary

When a validator's process is paused for about 10 s and then resumed, its responder can see a burst of broadcast queries from the peers that kept running. The burst exceeds the per-peer broadcast bucket, the responder reports `QueryLimitReached` (tag `Broadcast`), and the default moderator policy bans those honest peers for 24 hours. If enough peers are banned, the resumed validator stops producing its own points while its status and masterchain height look normal. The bans are stored in the moderator journal and restored on restart, so restarting does not help; `node mempool unban` does.

## Affected version

v1.0.0, commit `0212f725` (reproduced on the unmodified release binary). The audited derivative has the same receiver bucket and moderator policy.

## How to reproduce

Network: private four-validator network on loopback, all validators honest and on the same binary, default node configuration. Parameter 29: `min_sign_attempts` = 3, `broadcast_retry_millis` = 150. Steps: start with empty ban tables on all nodes; send `SIGSTOP` to node 1; after 10 s send `SIGCONT`; observe for 150 s with `tycho node mempool dump-bans`, own-point log lines and the last anchor round.

Observed on upstream v1.0.0: three runs (10 s, 20 s, 10 s again). The first two gave no ban. In the third, node 1 resumed at 04:47:07 UTC and logged 17 soft limits from its three peers within 336 ms, then two hard limits:

```
04:47:07.376556Z  WARN tycho_consensus::intercom::core::responder: concurrent queries soft limit reached tag=Broadcast peer_id=…
04:47:07.712232Z ERROR tycho_consensus::intercom::core::responder: query limit reached tag=Broadcast peer_id=…
04:47:07.712379Z ERROR tycho_consensus::intercom::core::responder: query limit reached tag=Broadcast peer_id=…
```

`dump-bans` then listed both honest peers with `until_millis − created_millis` = 86,400,000 (24 hours). In this run node 1 still produced its own points: its anchor was 12 rounds behind at 120 s and equal to the peers' at 150 s. No peer banned node 1.

Observed on the audited derivative (same bucket and policy):

- 2 s and 5 s pauses: no ban. 10 s and 20 s pauses: one honest peer banned for 24 hours each time, with the hard limit about 1.2–1.3 s after resume.
- One 10 s pause (run with a 2-minute ban for `QueryLimitReached`, otherwise default): hard limits against **all three** peers 0.3–0.4 s after resume, within 0.1 s of each other. Node 1's last own point stayed at round 144 and its anchor at 141 while the peers' anchors went from 289 to 485; its masterchain height kept following the peers. It produced a new point 0.8 s after the bans expired. With the default policy this would have been 24 hours.
- A validator stalled by such bans (on a network that also contained a misbehaving test node) was restarted twice: `dump-bans` showed the same bans after each boot and no own point appeared for 120 s. Running `tycho node mempool unban --peer-id <id>` for the two honest peers, without restart, gave a new own point 1.9 s later and an equal anchor at the next sample.
- Two of four validators paused together for 10 s (two runs): blocks paused while they were stopped, then resumed; no bans.

The outcome varies from run to run: no ban, one, two or three banned peers, with or without loss of own points. We did not find a pause length that always triggers it.

## Mechanism (read from upstream source; the timing is inferred)

- The responder checks each incoming broadcast against the sender's bucket and, on `Err`, logs `query limit reached`, reports `JournalNetworkEvent::QueryLimitReached` and answers hard-limited (`consensus/src/intercom/core/responder.rs:172-199`).
- The broadcast bucket is per peer (`consensus/src/intercom/core/bcast_rate_limit.rs:41-49`) with a window of `min_sign_attempts × broadcast_retry_millis` (450 ms here), `2 × min_sign_attempts` tokens and the same number of soft rejections (`bcast_rate_limit.rs:142-152`). After the soft rejections are used up, the next query is an error (`consensus/src/intercom/core/query/token_bucket.rs:23-33`).
- The default policy bans `QueryLimitReached` immediately for 24 hours (`consensus/src/moderator/config.rs:177-195`).
- A ban removes the peer from the overlay entries and sets its state to `Unknown` (`consensus/src/intercom/peer_schedule/locked.rs:54-68`). Bans are loaded from the journal at start (`consensus/src/moderator/impl_.rs:99-103`).
- Inferred, not measured: while the process is stopped the kernel keeps queuing the peers' broadcasts and retries, and they are all processed at resume time, so the bucket sees many queries from one honest peer within one window. The limiter cannot tell this from a peer that floods.

## Who can trigger it

Only the validator's own environment: a process freeze of about 10 s, as caused by `SIGSTOP`, a VM pause or live migration, host suspend, or a long swap or I/O stall. No remote party is needed and none was involved in the clean runs. It applies with default settings on every validator. The paused validator punishes honest peers, and it is the paused validator that loses its points. The failure is silent: status and masterchain height stay normal, and only own-point production and the anchor round show it.

## Suggested direction

1. Do not ban on a single over-limit burst. For example, ban only after the limit is exceeded in several consecutive windows, or after the local event loop has been running normally for some time.
2. Detect a local stall (a large monotonic-clock gap) and suspend hard limits for a short grace period after it.
3. Use a short default ban for `QueryLimitReached`, which is what the audited line does (below). The cost is that a real broadcast flooder is banned for minutes at a time instead of a day.
4. Make the state visible: a metric for active bans and a log line at start-up listing bans restored from the journal.

We have not evaluated (1) and (2) against a real flooder.

## What the audited line does

In the audited line the default `QueryLimitReached` ban is 2 minutes instead of 24 hours (`fix(consensus): shorten the default ban for a reached query limit` ([`77b23aadd1`](https://github.com/jouliene/tycho/commit/77b23aadd10c45f910449d6e1eaa05428fb98fcb))). On a live four-validator network with that default and a generated node configuration, the first 10 s pause made the validator ban two of its three peers for 2 minutes; during the ban it produced a point in every second round, and 15 ms after the bans were removed it was back at full rate with no operator action. The same value had first been tested on the previous release candidate through node configuration (`mempool.bans`, where every event tag must be listed and each duration must be longer than one minute, `consensus/src/moderator/config.rs:99-118,163-173`). With it, the stalled validator rejoined by itself 0.8 s after expiry. A node flooding download requests on the same network was still limited: about 17 million soft rejections in 12 minutes, flat memory, blocks continuing on all four nodes. The operating rule is to monitor own points and the last anchor round, not block height, and to run `node mempool unban` for honest peers when needed.

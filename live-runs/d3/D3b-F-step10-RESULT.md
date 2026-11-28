# D3b step 10 — upstream v1.0.0 control

The upstream `d1-base` release binary (SHA-256
`d5e1c87797b61b691c9969b4e9b33de0a580f1b7da757bd4f0b9c89b606926e3`)
ran in fresh four-honest-validator networks. The genesis consensus
parameters matched rc2: `min_sign_attempts=3`,
`broadcast_retry_millis=150`, and the other parameter-29 fields were
equal. Node 1 began without bans, received a `SIGSTOP`/`SIGCONT` pause,
and was observed for 150 seconds afterward.

| Run | Pause | Result on node 1 | Bans on nodes 2–4 | Own point / anchor at end |
| --- | ---: | --- | --- | --- |
| `d3b-f-base-p10-a3` | 10 s | No hard limit or ban | 0/0/0 | 648 / 645, peers 645 |
| `d3b-f-base-p20-a1` | 20 s | No hard limit or ban | 0/0/0 | 682 / 677, peers 677 |
| `d3b-f-base-p10-a4` | 10 s | `Broadcast` hard limits at 04:47:07.712 UTC; 24-hour bans of honest nodes 2 and 4 | 0/0/0 | 639 / 637, peers 637 |

In the positive 10-second repeat, node 1 resumed at 04:47:07 UTC.
Its log records a burst of 17 soft-limited broadcasts from the three
peers between 04:47:07.376 and 04:47:07.712, then hard-limit events
for node 4 (`e365bcb0…`) and node 2 (`fd5704ee…`) at 04:47:07.712.
Their identities are mapped by the `NodeStarted` journal records.
At 120 seconds node 1's anchor was 525 versus 537 on peers, but at
150 seconds all anchors were 637 and node 1 still produced its own
round-639 point. No peer banned node 1 in return.

**The false honest-peer ban is reproduced on unmodified upstream v1.0.0.**
The negative first 10-second attempt and 20-second attempt show that
triggering is sensitive to the broadcast arrival pattern, not a fixed
pause-duration threshold. This control does not reproduce permanent
loss of own-point production. The relevant receiver bucket and moderator
policy are unchanged from upstream; the rate-limit branch of
`consensus/src/intercom/core/responder.rs` differs only in wording of
the soft-limit log line. Other responder and broadcaster changes exist
between the versions, so source similarity alone would not have
established the runtime result.

Compact evidence for each successful run is in `D3b-F-evidence/<run>/`:
signals, status/anchor samples, per-node ban tables, persisted journal,
last own-point logs, hard-limit log excerpts, and the resume soft-limit
burst. Full logs remain on the server at `<server-workdir>/net/<run>/`.
Databases were deleted after each run, and no Tycho process remains.
Two preliminary upstream preparation attempts, `d3b-f-base-p10-a1`
and `a2`, failed before nodes started: rc2's `--allow-legacy` flag is
unsupported upstream, and upstream genesis still requires
`minter_public_key`. Their logs are retained in
`D3b-F-evidence/*-prep-failure/`; `prepare-network.sh` now applies those
edits only when appropriate for each binary.

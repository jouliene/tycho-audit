# F: honest-node lag under active download-flood injector

**FAIL for consensus rejoining, despite successful block-height catch-up.**
The 45-minute run `d3-f-rc2-download-flood-lag-a1`, global ID
`-20263021`, used frozen RC2 honest binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`
and test-only Byzantine binary SHA-256
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
Honest node 1 received sequential `SIGSTOP` durations of 10, 120 and 1,800
seconds while node 4 ran the `download-flood` mode.

| Pause | MC at first `SIGCONT` poll | Live peer MC | Time to within one MC block | Restart |
| ---: | ---: | ---: | ---: | --- |
| 10 s | 22 | 23 | immediate | None |
| 120 s | 29 | 59 | 5 s, both at MC61 | None |
| 1,800 s | 69 | 537 | 16 s, both at MC541 | None |

These are **block synchronization** measurements. Node 1's persistent
moderator journal shows `QueryLimitReached` bans at 00:38:06 UTC, one second
after the first 10-second resume. It banned honest node 2
(`42fc1f5797d64633248e4466bf6e4f140e2dab510dc99e23076b1dfbb54d5ec1`)
once and honest node 3
(`2cc9b256e354663803e980a2d15d0b1693e322167ec44da3b3105ea2466cfffe`)
twice; the journal also records a ban of the test node. The ban messages
give expiry on 2026-11-29 at 00:38:06 UTC, about 24 hours later. The
trigger is `QueryLimitReached`, not the review's anticipated
`FarFutureBroadcast`. The run cannot isolate whether the Byzantine traffic
or queued normal broadcasts after `SIGCONT` caused these bans.

Node 1's last own point was round **241** at 00:38:05 UTC, immediately
after that first resume. It produced no further own point through the
45-minute stop; nodes 2 and 3 produced round **9043** at 01:22:06 UTC.
At minute 45, all three held the same MC **697** block ID, and the runner's
final immediate check found common MC **700**. Yet node 1's
`tycho_mempool_last_anchor_round` was still **237** versus **9001** on
nodes 2 and 3. Its engine round had advanced to 8970 versus 9009, and
`node status` still reported `is_synced=true` and `in_current_vset=true`.
Thus block sync and engine-round movement concealed a stalled participant.

The injector's download dispatcher count rose 1,130,656→77,577,030 over
the run. During the 1,800-second stop it rose only 14,434,112→14,439,824
from minute 6 to 34, about 204/minute, because the injector waited for
queries to the stopped peer. Once node 1 resumed, the high-rate flood
returned. The prolonged pause therefore tested rejoining while the
misbehaving mode was active, with reduced attack throughput during the
pause itself.

The server harness wrote `PASS` because it checks MC heights, final MC ID,
processes and sample rows, not own-point production, anchor recovery or
honest-peer bans. Its analyzer marks measurement completeness false for
32 planned RPC timeouts while node 1 was under `SIGSTOP`; structural minute
coverage is complete. The **manual consensus-participation verdict is FAIL**.
The later 120-second and 1,800-second phases followed the first ban/stall,
so they do not isolate the effect of those durations; fresh-run repeats are
needed for that distinction.

Compact evidence, including all minute samples, signal/rejoin timing, CPU,
injector counters, persisted moderator journals, `last-own-point.txt`, and
analysis JSON, is at `F-evidence/d3-f-rc2-download-flood-lag-a1/`.
The committed live checkpoint at `F-lag-live-checkpoint/` preserves the
midrun mempool comparison and peer IDs. Full four-node stdout/journals and
databases remain on the server under
`<server-workdir>/net/d3-f-rc2-download-flood-lag-a1/`.
The network stopped with zero Tycho processes.

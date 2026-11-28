# Node panics at start-up in `DagRound::new` when restarted soon after the consensus genesis once two validator-set changes exist

## Summary

A validator restarted, or a new node cold-booted, within the first `max_total_rounds` rounds after the consensus genesis panics at `consensus/src/dag/dag_round.rs:104` ("1 peers is not enough to run consensus for Round(4)") if its local masterchain state already contains the second validator-set key block after that genesis. The start-up path rebuilds the DAG front from the genesis round, but the peer schedule no longer covers the rounds before the previous switch. The node recovers only after its own `max(last DB round, top-known anchor)` reaches `genesis + max_total_rounds`, so a supervisor sees a crash loop until then. The rest of the network is not affected.

## Affected version

v1.0.0, commit `0212f725` (reproduced on the unmodified release binary on the first attempt). The audited derivative has the same behaviour.

## How to reproduce

Network: private four-validator network on loopback, elections enabled, elected period 180 s, parameter 29 with `max_total_rounds` = 1210, measured rate 3.32 rounds per second. Consensus genesis round 3, so the window ends at round 1213.

Observed on upstream v1.0.0 (times UTC):

1. Validator-set key blocks MC 35 (switch round 612) at 05:09:49 and MC 86 (switch round 1823) at 05:12:50.
2. 05:12:51.65: `SIGTERM` to node 4 at engine round 1020 (all four at round 1020, MC 86).
3. 05:13:52.80: node 4 started on its database. 05:13:53.69:

```
ERROR rounds{since=1020}:round{current=1020}: tycho_util::cli::logger: panic: panicked at consensus/src/dag/dag_round.rs:104:65:
1 peers is not enough to run consensus for Round(4)
   7: DagRound::new::{closure#0}  at ./consensus/src/dag/dag_round.rs:104:65
   9: DagRound::new               at ./consensus/src/dag/dag_round.rs:104:46
  10: DagRound::new_next          at ./consensus/src/dag/dag_round.rs:76:9
  11: DagFront::fill_to_top       at ./consensus/src/dag/front.rs:102:36
  12: Engine::pre_run             at ./consensus/src/engine/impl_.rs:146:24
  13: Engine::run                 at ./consensus/src/engine/impl_.rs:360:59
  14: EngineRecoverLoop::run_loop at ./consensus/src/engine/lifecycle/recover.rs:59:36
```

Nodes 1–3 continued (MC 113, round 1373, 105 s later).

On the audited derivative, with the same parameters, the stopped node was started three times: at network round about 1216 (local anchor 1005, DAG top 1014) it panicked 1 s after start; at round 1618 (local anchor 1197) it panicked 3.8 s after start; at round 1658 (local anchor 1625) it started and produced its own points. The deciding value was the node's local anchor, not the network round: each start downloaded more blocks before the mempool started. A fresh node with an empty database, started on the audited derivative after the same two set changes, panicked with the same message during cold boot. Outside the window, six restart types passed on the audited derivative (three `SIGTERM` restarts, one `SIGKILL`, all four validators at once, a cold fifth node), with no block-id mismatch.

## Mechanism (read from upstream source; the last two points are inferred)

- `Engine::pre_run` takes `dag_top_round = max(last_db_round, top_known_anchor, genesis + 1)` (`consensus/src/engine/impl_.rs:116-140`) and calls `DagFront::fill_to_top` (`impl_.rs:146`).
- `fill_to_top` resets the front only when `new_top >= last_back_bottom + max_total_rounds` (`consensus/src/dag/front.rs:77-98`). Below that, it keeps the bottom at the genesis and creates every round from the current top up to `new_top` (`front.rs:100-103`).
- Each `DagRound::new` reads `peer_schedule.peers_for(round)` (`dag_round.rs:91-94`) and panics if the set is not a valid `PeerCount` for a round after the genesis (`dag_round.rs:103-104`).
- The peer schedule holds three started epochs and one scheduled one (`consensus/src/intercom/peer_schedule/epoch_starts.rs:5-52`). It is initialised from `prev_vset_switch_round` and `vset_switch_round` of the masterchain state (`collator/src/mempool/impls/common/v_set_adapter.rs:10-19`). After two set changes these are the first and the second elected sets, so rounds between the genesis and the first switch round have no correct peer set. We infer that they resolve to the slot holding the single genesis peer (`dag_round.rs:105-107` requires one peer at the genesis round). We did not trace which slot is returned.
- There is a start-up guard, `cannot start from outdated peer sets`, in `collator/src/mempool/impls/std_impl/mod.rs:107-122`. It compares an estimated sync bottom (`top_processed_to_anchor - reset_rounds`, at least the genesis) with `prev_vset_switch_round`, while `fill_to_top` uses `max_total_rounds` and the genesis as the real bottom. The guard did not stop these starts; we infer that the two calculations disagree inside the window.

## Who can trigger it

Two conditions must hold at the restarting node: (a) its applied masterchain state contains the second validator-set key block after the consensus genesis, and (b) `max(local DB round, local top-known anchor) < genesis + max_total_rounds`.

- Ordinary elections: on the test network the first set change came about `E − 70 s` after the genesis and the second about `2E − 70 s` after it (E = elected period). So (a) and (b) coincide only if `2E − 70 s < max_total_rounds × round duration`, i.e. E below about 217 s at 0.30 s per round. With an elected period of hours this does not happen in ordinary operation.
- After a parameter-29 change the genesis moves to the current anchor (`collator/src/collator/do_collate/finalize.rs:1453-1463`) and the window reopens. It is reachable only if two set changes follow within about `max_total_rounds` rounds and a node restarts or joins in the same minutes. Two set changes that close together also trigger the permanent halt in the companion issue about a validator-set change during a pending switch, which is the more severe outcome.
- Only the restarting or joining node is affected. A remote party cannot cause it.

## Suggested direction

We are unsure which is the cleanest fix. Possible directions:

1. Do not build front rounds that the peer schedule cannot describe: start `fill_to_top` at no lower than the oldest epoch start the schedule holds, or take the reset branch whenever the needed range begins before it.
2. Make the guard in `std_impl/mod.rs` use the same bottom that `fill_to_top` will use, and return an error that the recover loop retries after more blocks are applied, instead of panicking.
3. Replace the `panic!` in `DagRound::new` with an error for this case, so that the existing recover loop (`recover.rs`) can wait for a newer top-known anchor.

## What the audited line does

Nothing in the node. The audited line relies on operating rules: an elected period of hours, no validator-set change soon after a parameter-29 change, and, for a node in a crash loop inside the window, letting it retry until its local anchor passes `genesis + max_total_rounds`.

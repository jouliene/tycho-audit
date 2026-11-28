# D3b restart item (steps 1–4): restart after validator-set changes

All runs: fresh private four-validator election networks on the shared
server, loopback only, cores 0–15. Harness `d3b-restart-run.sh` (modes
`window`, `third`, `outside`), staged as `net/d3-f/d3b-restart-run.sh`, with
`prepare-network.sh` (election mode; `D3_ELECTED_FOR` overrides the 180 s
elected period, default unchanged). Binaries: rc2 SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`; upstream
v1.0.0 (`d1-base`) as recorded in each run's `binary-sha256.txt`.
Evidence: `D3b-R-evidence/<run>/`.

## NEW FINDING — the network halts at the third validator-set key block (upstream and rc2)

**Blocks stop permanently** when a validator-set key block arrives before
the switch round scheduled by the previous one. With the D3 test parameters
(elections every 180 s, about 3.3 consensus rounds per second, switch rounds
at least `max_total_rounds` = 1210 rounds apart) this happens at the third
validator-set key block, about 7.5 minutes after genesis, without any
restart or fault injection.

| Run | Binary | Key blocks (MC: scheduled switch round) | What happened | Last common MC |
| --- | --- | --- | --- | --- |
| `d3b-r-rc2-out-a1` | rc2 | 36: 608, 86: 1819, **132: 1819** (round then 1537) | 05:42:47 UTC, 18 s after key block 132: nodes 2, 3 and 4 exit with `Error: validation session must change when validation set changes`. Node 1 stays up alone at MC136 / round 1600 and cannot advance. Restarting all four on their databases (05:55:51): nodes 1, 2 and 3 exit again with the same error within a second of starting the mempool; node 4 stays up but alone. **Permanent halt.** | 136 (same block ID on all four, MC130–136 compared) |
| `d3b-r-base-third-a1` | upstream v1.0.0 | 35: 612, 86: 1823, **130: 1823** (round then 1539) | 06:07:56 UTC, 20 s after key block 130: **all four** exit with `Error: collation manager main flow failed … validator session already exists: (-1:8000000000000000, (1823, 1823))`. | 136 (same block ID on all four) |

Last own points: rc2 nodes 2–4 at round 1599 (05:42:47.43), node 1 at
round 1600 (05:42:47.82); nothing later. The rc2 restart attempt is in
`D3b-R-evidence/d3b-r-rc2-out-a1/d3b-halt-restart/` (`samples.tsv`: no node
has a control status; `node[1-3]-errors.log`: the error again).

Mechanism (code identical in upstream for the relevant parts):

- The third key block replaced a validator set whose switch round (1819 or
  1823) had not been reached yet. The collator then keeps the pending switch
  round: `collator/src/collator/do_collate/finalize.rs:1567-1570`
  (`is_curr_switch_after_pause`: "just overwrite (skip) outdated v_set
  preserving prev_* attributes"), so `vset_switch_round` and
  `catchain_seqno` stay the same while parameter 34 changes.
- The validation session id is exactly that pair,
  `slasher-traits/src/validator.rs:17-26`.
- rc2: the slasher's state handler sees a new current set with an unchanged
  session id and returns an error,
  `slasher/src/lib.rs:239-246,293-312` (`anyhow::ensure!(session_changed,
  "validation session must change when validation set changes")`). The
  error stops the node; on restart the same masterchain state is processed
  again and fails again.
- upstream: the same `ensure!` exists (the rc2 slasher diff, commit
  `6dd719c34`, only changes parameter-666 handling), but the collation
  manager failed first: `collator/src/validator/impls/std_impl/mod.rs:118-123`
  (`validator session already exists`) bails because a session with the same
  id is already registered.

Reachability: it needs two validator-set changes closer together than the
scheduled switch, i.e. validator-set key blocks more often than about
1,210 rounds (about 365 s at this network's 3.32 rounds/s; the collator
spaces each switch at least `max_total_rounds` after the previous one,
`finalize.rs:1571-1577`). Natural elections with an elected period of
hours do not do that. A network whose elected period is below about 365 s,
or an operator or governance action that changes parameter 34 twice within
about 1,210 rounds (for example right after a parameter-29 change, which
also restarts the spacing), halts in the same way. No D3 run before D3b had
a third validator-set key block inside that spacing (`d3-rc2-govern-a1` had
its second at key block 185, nine minutes after the first), which is why it
was not seen earlier. The test networks for step 3 and for the governance
item were therefore run with a 420 s elected period.

## Step 1 — upstream control inside the window

`d3b-r-base-win-a1` (upstream v1.0.0, D3 parameters, 180 s elections),
first attempt:

- Consensus genesis round 3; window end `3 + 1210 = 1213`.
- Validator-set key blocks: MC35 (switch round 612) at 05:09:49 UTC and
  MC86 (switch round 1823) at 05:12:50.
- 05:12:51.65: node 4 stopped cleanly (`SIGTERM`) at engine round **1020**
  (all four at round 1020, MC86).
- 05:13:52.80: node 4 started on its database. 05:13:53.69: panic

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

Nodes 1–3 continued: MC102 / round 1223 at +60 s, MC113 / round 1373 at
+105 s. **Upstream fails the same way; the failure is not ours.** Full
backtrace: `D3b-R-evidence/d3b-r-base-win-a1/panic-node4.head.log`.

## Step 2 — rc2 inside the window, then past it

`d3b-r-rc2-win-a1` (rc2, same parameters):

| Start | UTC | Network round | Node 4 local state at start (MC, top-known anchor) | DAG top used | Result |
| --- | --- | ---: | --- | ---: | --- |
| stop | 05:20:27.75 | 1013 | MC86 (key blocks 35 → switch 604, 86 → switch 1815) | — | clean `SIGTERM` |
| 1 | 05:21:27.89 | ≈1216 | MC86, anchor 1005 | 1014 | **panic** `dag_round.rs:104:65`, `Round(4)`, 1 s after start |
| 2 | 05:23:28.73 | 1618 | MC101, anchor 1197 | 1197 | **panic**, same line, 3.8 s after start |
| 3 | 05:23:40.79 | 1658 | MC134, anchor 1625 | 1625 | **started**; own points from 05:23:42.26 (round 1662) |

After start 3, node 4 produced 1,562 own points through round 3223 (node 1:
1,567 through 3222), its MC260 block ID equalled node 1's, and the final
sample (05:31:32) had all four at MC269 and anchor 3217.

What decides success is not the network round but the node's own
`max(last DB round, top-known anchor of its locally applied masterchain
state)` (`consensus/src/engine/impl_.rs:120-142`). Every start downloads a
few more blocks before the mempool starts, so the local anchor creeps
forward (1005 → 1197 → 1625); once it is at or above `genesis + 1210`,
`fill_to_top` takes the reset branch (`front.rs:77-97`) and the node starts.
**Starts needed: three (two panics).** A supervisor that restarts every
10 s would see a crash loop as long as the network itself is inside the
window (each start panics about 1–4 s in), and then, once the network round
is past `genesis + 1210`, one or two more panics before the node joins —
here 12 s after the network passed round 1613.

Harness limit, stated plainly: the `supervisor.tsv` rows 3–40 are invalid.
The harness's process probe (`pgrep -P <run-node.sh pid>`) did not see the
running node from start 3, so it kept launching new instances; each exited
with `failed to create HTTP listener: Address already in use` (38 times)
while the start-3 process kept running. The table above comes from node 4's
own log (`node4-starts.log`). The probe was replaced by a command-line match
before any later run.

## Step 3 — rc2 outside the window

**PASS** on `d3b-r-rc2-out-a2` (rc2, elected period 420 s instead of 180 s
so that the network survives its validator-set key blocks; everything else
as in D3). The first attempt `d3b-r-rc2-out-a1` with 180 s elections halted
at its third validator-set key block before any restart (finding above).

Validator-set key blocks (MC: scheduled switch round): 36: 616 (06:12:48),
154: 2004, 273: 3404, 391: 4796, 507: 6188, 609: 7476 (06:47:47). Genesis
round 3; the restarts began at round 4633, 3,420 rounds past the window
end, after four validator-set key blocks.

| Case | Node | Signal, downtime | Stop UTC | Round at stop | Vset key blocks so far | MC at stop | Panic | Caught up (MC within 1) | First own point after start | Stored-ID comparison |
| --- | ---: | --- | --- | ---: | ---: | ---: | --- | ---: | --- | --- |
| R1, 10 s after key block 391 | 2 | `SIGTERM`, 60 s | 06:33:57.67 | 4633 | 4 | 394 | no | 3 s | +0.6 s (06:34:59.36) | 435 common, 0 mismatch |
| R2, 59 rounds before switch round 6188 (switch happened while down) | 3 | `SIGTERM`, 60 s | 06:41:28.66 | 6129 | 5 | 518 | no | 3 s | +0.7 s | 566 common, 0 mismatch |
| R3, arbitrary; node 1 = first bootstrap peer | 1 | `SIGTERM`, 60 s | 06:43:08.23 | 6460 | 5 | 544 | no | 3 s | +0.6 s | 595 common, 0 mismatch |
| R4 | 4 | `SIGKILL`, 60 s | 06:44:47.80 | 6789 | 5 | 570 | no | 3 s | +0.6 s | 622 common, 0 mismatch |
| R5, all four at once | 1–4 | `SIGTERM`, 30 s | 06:46:27.40 | 7119 | 5 | 595 | none on any node | all four ≥ MC598 12 s after start | 139 own points each within 42 s | 643 common, 0 mismatch |
| R6, cold fresh node 5 (empty DB) while node 1 is down | 5 | node 1 `SIGTERM` | 06:48:12.17 | 7358 | 6 | — | no | node 5 synced in 12 s | (not a validator) | 656 common among 2–5; after node 1 restarted 662 common among all five, 0 mismatch |

Each restarted validator produced at least 24 own points in the first
seconds (`own_points_120s` stops counting at 5+ after the first check).
Final sample: all five nodes at MC625; validators' anchors 7477. No node
log of this run contains `panicked at`, `validation session must change` or
`already exists`. Node 1's bootstrap entry in `global-config.json` is the
first one (`127.0.0.1:20001`, `first-bootstrap-peer.json`); as in D4 the
logs do not show which peer node 5 actually contacted, so "it booted with
the first bootstrap peer down" is established, "it tried that peer" is not.

Limit: the restarts were done on a network with a 420 s elected period,
not 180 s. With 180 s the network cannot reach the outside-the-window
state at all, because it halts at the third validator-set key block.

## Step 4 — bound

Measured rate: 3.32 rounds/s (upstream 1020 → 1223 in 61.2 s, 1223 → 1373 in
45.1 s; rc2 identical within 1 %). `max_total_rounds` = 1210 rounds = 364 s.

The restart panic needs, at the restarting node, both (a) a locally applied
masterchain state that already contains the second validator-set key block
after the consensus genesis, and (b) `max(local DB round, local top-known
anchor) < genesis + 1210`. With natural elections, the first validator-set
key block comes at about `E − 70 s` after genesis and the second at about
`2E − 70 s` (E = elected period; here 110 s and 290 s), so (a) and (b) can
coincide only if `2E − 70 s < 1210 × d`, where `d` is the round duration:
E < about 217 s at `d` = 0.30 s. For an elected period of hours the round
duration would have to be tens of seconds. Not reachable by elections on a
production network.

A parameter-29 consensus-configuration change resets the genesis to the
current processed anchor (`finalize.rs:1553-1564`) and restarts the window.
On a long-lived network it reopens only if two validator-set key blocks
follow within about 1,210 rounds (about 6 minutes at this rate) of that
change, and a validator restarts during the same few minutes with that
state already applied. That requires deliberate set changes (master key or
governance) right after the p29 change; and two set changes that close
together trigger the halt above anyway, which is the more severe outcome.

## Part A status

- The original Part A restart panic and the Part D item 4 cold-boot panic
  are confirmed as the same upstream behaviour (step 1), limited to a
  restart inside `genesis + 1210` rounds after two validator-set key blocks
  (step 4: unreachable with production elected periods). Outside that
  window, every restart type passed, including the cold boot with the first
  bootstrap peer down (step 3). On those two points Part A and Part D item 4
  can pass for production timings.
- **Part A nevertheless stays FAIL** because of the halt at the third
  validator-set key block, which is an availability failure of the network
  as a whole (permanent; restart reproduces it) and exists in upstream
  v1.0.0 too. It is reachable only when validator-set changes come faster
  than about 1,210 rounds apart; whether the launch network can ever see
  that (short elected period, governance or master-key changes of
  parameter 34, a p29 change followed by set changes) has to be decided
  before certification, and an upstream fix is needed if it can.

Databases of all D3b-R runs were deleted after recording; logs and the
`d3b/` evidence directories remain under `<server-workdir>/net/<run>/`.

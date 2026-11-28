# D3b governance steps 6–7: repair of a stored malformed parameter, rotation while stuck

Harness `d3b-gov-run.sh` (staged as `net/d3-f/d3b-gov-run.sh`) with
`d3b-config-view.py`. Fresh rc2 four-validator election networks (binary
SHA-256 `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`),
loopback only. **Elected period 420 s** (elections open 120 s and close
20 s before the end of a period, stakes held 60 s, so a stake is frozen
until `utime_since + 480 s`). The D3 default of 180 s was not used: with
it, validator-set key blocks come faster than the consensus switch spacing
and the network halts at the third one (`D3b-R-restart-RESULT.md`), which
would mix two failures. Election clients: idempotent `tycho elect once`
every 15 s and `tycho elect recover` every 60 s for each validator.

Sequence on each network, after the first normal rotation (S0 active):
master-key `set-param 14` (`masterchain_block_fee` +1) → master-key
`set-param --raw-value 1` with an empty cell (malformed elector address) →
`set-param 14` (+2) → wait for the next election (S1) → master-key repair
`set-param --raw-value 1 <original value>`.

What the columns mean:

- **active**: what the node uses — `getBlockchainConfig` over RPC, which is
  what `tycho tool bc get-param --rpc …` prints. This is the command that
  shows the ACTIVE configuration.
- **stored**: the config contract's own dictionary (first reference of its
  account data), read with `d3b-config-view.py`. `tycho tool bc
  list-proposals` / `gen-proposal` also read this storage
  (`cli/src/util/config.rs:36-47`), so during the stuck period they work
  from values that are not active.
- hashes are representation hashes of the parameter cells (first 12 hex
  digits here; full values in `timeline.tsv` / `timeline.jsonl`). The
  elector's `vset_hash` is the same hash of parameter 34.
- elector state: `tycho elect get-state --rpc … --force-rpc`.

## Run 1 — early repair: `d3b-g-rc2-early-a2`

(`d3b-g-rc2-early-a1` was stopped by the operator after 2 minutes, before
the sequence started, to fix a counter in the harness; no result.)

S0 = `29596e3feeb1…` (elect_at 1795848966 = 06:56:06 UTC, `utime_until`
07:03:06). S1 = `ad3d505da1b5…` (`utime_since` 07:03:06, `unfreeze_at`
1795849866 = 07:11:06). S2 = `a40b0c6bc59e…`.

| UTC (2026-11-28) | MC | Event | Node active 34 | Contract stored 34 | Elector state |
| --- | ---: | --- | --- | --- | --- |
| 06:54:17 | 3 | genesis set | `1534da07e765` | `1534da07e765` | election 1795848966 open, 0 members |
| 06:56:10 | 36 | rotation 1 (key block 36) | S0 `29596e3feeb1` | S0 | active_id 1795848966 |
| 06:56:18 | 38 | p14 = 1,700,000,001 **active** (key block 38) | S0 | S0 | — |
| 06:56:20 | 39 | malformed p1 stored; all four `rejecting config contract update: config param 1: cell underflow` at MC39 | S0 | S0 | stored p1 `96a296d224f2` vs active `9ceb31355c2c` |
| 06:56:24 | 40 | p14 = …002 stored (`1729b9d6e79c`), **not active**: rejected again at MC40 (`config param 1`); active p14 stays …001 | S0 | S0 | — |
| 07:01:13 | 121 | election 1795849386 announced | S0 | S0 | current_election open |
| 07:02:47 | 148 | election closed; contract stores p36 = S1; rejected at MC148 (`config param 1`) | S0, active 36 null | S0, stored 36 S1 | finished=true, 4 members, 120,000; past elections S0, S1 |
| 07:03:08 | 154 | contract rotates stored 36 → 34 at S1 `utime_since`; rejected at MC154 | **S0** | **S1** | still finished=true, no new election |
| 07:03:06 → 07:04:06 | 154–170 | S0 past its `utime_until`; blocks continue with S0 | S0 | S1 | — |
| 07:04:06 | 170 | **repair**: master key writes original p1 | S0 | S1 | — |
| 07:04:09 | 171 | **key block 171**: config admitted; active p1 original, active p14 = …002 (the stuck value), active 34 = S1 | **S1** | S1 | active_id 1795849386 (S1); S0 unfreeze_at moved to 07:05:11 |
| 07:05:17 | 190 | S0 stakes released (credits 4, then recovered by the clients: wallets 39,999 → 70,061) | S1 | S1 | past elections: S1 only |
| 07:08:10 | 239 | **next election announced** (elect_at 1795849806) | S1 | S1 | open, 0 → 4 members, 120,000 |
| 07:09:51 | 267 | election closed, p36 = S2 **active** at key block 267 | S1 (36: S2) | S1 (36: S2) | finished=true |
| 07:10:12 | 273 | rotation to **S2** at key block 273 | **S2** | S2 | — |
| 07:10:16 | 274 | p14 = …003 **active** at key block 274 | S2 | S2 | — |

All four nodes rejected exactly four candidates (MC39, 40, 148, 154), all
with `config param 1: cell underflow`. Blocks never stopped. Final stored
block comparison over all four: 290 common keys, 0 mismatches.

## Run 2 — late repair: `d3b-g-rc2-late-a1`

S0 = `35bbc7fd6869…` (elect_at 1795850015 = 07:13:35 UTC, `utime_until`
07:20:35). S1 = `e49100e51618…` (`utime_since` 1795850435 = 07:20:35,
`utime_until` 07:27:35, `unfreeze_at` 1795850915 = 07:28:35). Repair
scheduled two periods after S1's `unfreeze_at`.

| UTC (2026-11-28) | MC | Event | Node active 34 | Contract stored 34 | Elector state |
| --- | ---: | --- | --- | --- | --- |
| 07:11:46 | 3 | genesis set | `90f36be923b9` | `90f36be923b9` | election 1795850015 open |
| 07:13:38 | 35 | rotation 1 (key block 35) | S0 `35bbc7fd6869` | S0 | active_id 1795850015 |
| 07:13:48 | 38 | p14 = …001 **active** (key block 38) | S0 | S0 | — |
| 07:13:50 | 39 | malformed p1 stored; rejected by all four at MC39 | S0 | S0 | — |
| 07:13:53 | 40 | p14 = …002 stored, rejected at MC40, not active | S0 | S0 | — |
| 07:18:43 | 121 | election 1795850435 announced | S0 | S0 | open |
| 07:20:17 | 148 | election closed; stored p36 = S1; rejected at MC148 | S0 (36 null) | S0 (36 S1) | finished=true, 4 members, 120,000 |
| 07:20:37 | 154 | contract rotates stored 36 → 34; rejected at MC154 | **S0** | **S1** | finished=true |
| 07:20:35 → 07:42:39 | 156–526 | S0 past its `utime_until` for 22 minutes; blocks continue; **no election announced** (S1's finished election stays `current_election`) | S0 | S1 | — |
| 07:28:42 | 290 | S1 passes `unfreeze_at`: its past-election entry deleted, S1 stakes credited (credits 4) and recovered (wallets 39,999 → 69,999) although S1 never validated | S0 | S1 | past elections: S0 only; active_id still S0 |
| 07:42:39 | 526 | **late repair**: master key writes original p1 | S0 | S1 | — |
| 07:42:42 | 527 | **key block 527**: config admitted; active p14 = …002, active 34 = S1 (expired since 07:27:35) | **S1** | S1 | **active_id 0**, active_hash S1; S0 unfreeze moved to 07:43:43 |
| 07:43:46 | 545 | S0 stakes released; later recovered (wallets → 100,218) | S1 | S1 | past elections empty, credits 0 |
| 07:42:42 → 08:03:48 | 527–884 | three election periods after the repair: **no election announced**; `current_election` remains the finished 1795850435 | S1 | S1 | active_id 0 |
| 08:03:48 | 884 | master key `tool bc set-elector-code` with the elector's own current code (hash `fb49b438e47a…`); config seqno went 4 → 5 (accepted by the config contract) | S1 | S1 | — |
| 08:03:48 → 08:17:48 | 884–1120 | two more periods: **still no election**; elector state unchanged (`current_election` 1795850435 finished, active_id 0, no past elections, no credits) | S1 | S1 | — |

All four nodes rejected the same four candidates (MC39, 40, 148, 154).
Blocks never stopped: MC1120 at the end; final comparison over all four
1,064 common stored keys, 0 mismatches. At the end no validator has any
stake in the elector (all returned), and the validating set S1 is 50
minutes past its `utime_until`.

## Predictions from `v2/reviews/D3b-step8-voted-repair.md`

| # | Prediction | Verdict | Observed |
| --- | --- | --- | --- |
| 1 | While the rejected parameter is stored, S1 never becomes active; the node keeps S0 after S0's `utime_until`; no further election is announced | **CONFIRMED** | Both runs: stored 34 = S1 and active 34 = S0 from MC154; S0 validated 60 s (run 1) and 22 min (run 2) past its `utime_until`; `current_election` stayed the finished S1 election and no election was announced in four periods (run 2, 07:20 → 07:42); blocks continued throughout |
| 2 | Early repair (before S1's `unfreeze_at`): node switches to S1 at once, elector confirms S1, elections resume, S2 becomes active | **CONFIRMED** | Run 1: repair 07:04:06 → key block 171 three seconds later with S1 active and elector active_id = S1; next election announced 07:08:10, S2 in p36 at key block 267 and active at key block 273; one more valid p14 took effect at key block 274 |
| 3 | Late repair (after `unfreeze_at`): node switches to S1, S1's stakes already returned, no further election ever (stall until elector code replaced) | **CONFIRMED** | Run 2: S1 stakes returned at 07:28:42 while S1 had not validated; repair at 07:42:39 → S1 active at key block 527, elector active_id 0, no past elections; no election in the next five periods (35 min), including two periods after the elector-code reinstall |
| 4 | Recovery with `SET_ELECTOR_CODE` | **NOT DEMONSTRATED** | Reinstalling the same elector code with `tool bc set-elector-code` (no `--upgrade-args`) was accepted by the config contract (seqno 4 → 5) but changed nothing in the elector's state or behaviour for two periods. Whether new code, or `--upgrade-args` that reset `current_election`, would recover was not tried; no recovery could be demonstrated in this run |

## What the CLI shows

- `tycho tool bc get-param --rpc <rpc> <idx>` shows the **active** value
  (it calls `getBlockchainConfig`, `cli/src/cmd/tools/bc.rs:83-106`). During
  the stuck period it showed p1 original and p14 = …001 while the contract
  held the malformed p1 and p14 = …002. This is the command to use for "what
  is in force".
- The contract's stored dictionary — what `list-proposals`, `gen-proposal`
  and `set-param`'s internal checks read (`cli/src/util/config.rs:36-47`,
  `bc.rs:644`) — differs and is not shown by `get-param`. There is no CLI
  command that prints the stored value of one parameter; `d3b-config-view.py`
  reads it from the account data.
- `tycho elect get-state` shows `current_election`, `past_elections`,
  `active_id` / `active_hash`, which together reveal the stall:
  `current_election.finished = true` with no matching active set, and later
  `active_id = 0`.

## Operator recovery procedure (from these runs)

1. After every master-key change, confirm a new key block and the new value
   with `tool bc get-param --rpc` (active), not only that the message was
   delivered. A `rejecting config contract update: config param N: …` line
   in any validator log means the stored dictionary is now poisoned.
2. Repair at once with the master key: `tool bc set-param [--raw-value] N
   <last active value>` (take the value from `get-param --raw-value N`
   before the bad change or from the active config). The repair key block
   follows within seconds and also activates every valid change that was
   stuck behind it (here p14 = …002 and the contract-rotated validator set).
3. Deadline: S1's `utime_since + validators_elected_for + stake_held_for`
   (S1 = the first set elected after the bad change; its `unfreeze_at` in
   `elect get-state`'s `past_elections`). Repaired before it, elections
   resume by themselves (run 1). Repaired after it, the elector never starts
   another election (run 2), the active set has no stake behind it, and
   reinstalling the same elector code does not help; a real elector code
   change or state reset would be needed and was not demonstrated.
4. Until repaired, the network keeps producing blocks with the old set for
   as long as observed (here up to 22 minutes past its term), so the
   immediate risk is governance and economic, not liveness.

## Step 6 (repair procedure) and step 8

Step 6 is covered by run 1: the valid p14 before the bad p1 took effect
(key block 38); the valid p14 after it was stored but stayed inactive
through two election-related candidates; the master-key rewrite of the
original p1 produced key block 171 in about 3 s, which made the whole
stored dictionary active, including the stuck p14 = …002 and the
contract-rotated validator set S1; one more valid change (p14 = …003) then
took effect normally at key block 274.

Step 8 (repair without the master key) is answered in
`v2/reviews/D3b-step8-voted-repair.md`.

## Part B status

The working explanation is confirmed: admission is all-or-nothing over the
contract's whole stored dictionary, so the D3 bookend expectation ("then a
valid change again") was wrong as written, and the bookend "FAIL" is the
intended behaviour plus a recoverable state. Recovery by the master key
works and is fast. But a bad stored parameter left in place past one
`unfreeze_at` (8 minutes on this test network; on a production network
`validators_elected_for + stake_held_for` after the next election) leaves
the elector permanently without elections, and that was not recoverable
in this run. **Part B: PASS for admission and master-key recovery; FAIL
(open) for the late-repair elector stall**, which needs an upstream fix or
a demonstrated elector recovery procedure, and an operating rule that no
config change is submitted without validating it with the node predicate
first (`D3b-step8-voted-repair.md` §6).

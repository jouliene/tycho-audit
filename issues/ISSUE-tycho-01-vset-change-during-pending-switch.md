# All validators stop permanently when a validator-set key block arrives before the previously scheduled switch round

## Summary

When a key block changes the current validator set (parameter 34) while the switch round scheduled by the previous change has not been reached, the collator deliberately keeps the pending switch round, so the validation session id `(catchain_seqno, vset_switch_round)` does not change although the set does. The collation manager then tries to register a second validator session with the same id and the node exits with `validator session already exists`; on the unmodified v1.0.0 binary all four validators of a test network exited within the same second and block production stopped. The slasher has a matching invariant (`validation session must change when validation set changes`) that, on a build where it is reached first, makes the node exit again on every restart.

## Affected version

v1.0.0, commit `0212f725` (reproduced on the unmodified release binary). The audited derivative has the same behaviour.

## How to reproduce

Network: private four-validator network on loopback, elections enabled, elected period 180 s, parameter 29 with `max_total_rounds` = 1210. The measured consensus rate was 3.32 rounds per second, so `max_total_rounds` is about 364 s. No fault injection and no restart are needed; let elections run.

Observed on upstream v1.0.0 (times UTC):

| Validator-set key block (MC seqno) | Scheduled switch round |
| ---: | ---: |
| 35 | 612 |
| 86 | 1823 |
| 130 (consensus round at that moment: 1539) | 1823 (unchanged) |

Every validator logged the same switch round for both changes:

```
06:04:55.648978Z INFO ...{block_id=-1:8000000000000000:85}:tka{seq_no=1001}: tycho_consensus::intercom::peer_schedule::impl_: Apply current validator subset len=4 vset_len=4 start_round=1823
06:07:36.051255Z INFO ...{block_id=-1:8000000000000000:130}:tka{seq_no=1533}: tycho_consensus::intercom::peer_schedule::impl_: Apply current validator subset len=4 vset_len=4 start_round=1823
```

At 06:07:56, about 20 s after key block 130, all four processes exited with:

```
Error: collation manager main flow failed
Caused by:
    validator session already exists: (-1:8000000000000000, (1823, 1823))
```

The last masterchain block, MC 136, had the same block id on all four nodes. With 180 s elections this happens at the third validator-set key block, about 7.5 minutes after genesis.

Observed on the audited derivative (same parameters, separate network, key blocks 36 → 608, 86 → 1819, 132 → 1819): three of four validators exited 18 s after key block 132 with `Error: validation session must change when validation set changes`. When all four were restarted on their databases, the same three exited again within a second of the mempool starting; the remaining node stayed up alone and could not advance. A restart of the upstream network was not attempted, so "restart does not cure it" is observed on the audited build only. For upstream it is inferred: the slasher check below is the same in v1.0.0 and runs on every masterchain state.

## Mechanism (read from upstream source)

- `collator/src/collator/do_collate/finalize.rs:1419` sets `is_curr_switch_after_pause` when the scheduled `vset_switch_round` is later than the round at which the mempool would resume. In that case `round()` returns `after_pause_round.max(consensus_info.vset_switch_round)`, i.e. the already scheduled round (`finalize.rs:1466-1469`, comment "just overwrite (skip) outdated v_set preserving prev_* attributes"). `apply()` keeps `prev_*` (`finalize.rs:1532-1535`) and writes the same `vset_switch_round` (`finalize.rs:1538`). The unit test at `finalize.rs:1743-1764` asserts this, so keeping the round is intended.
- In `CatchainSeqnoMode::Original`, `catchain_seqno` is the switch round itself (`finalize.rs:1552-1553`). The mode is chosen by `CapCreateStatsEnabled` (`block-util/src/block/block_proof_stuff.rs:567-578`). The observed id `(1823, 1823)` shows that the test network was in this mode. In `Sequential` mode the seqno would be incremented (`finalize.rs:1554-1557`); that mode was not tested.
- The session id is exactly that pair (`slasher-traits/src/validator.rs:12-26`; collator alias `collator/src/validator/mod.rs:57`).
- `collator/src/manager/state_update_handler.rs:270-279` finishes the existing session and starts a new one when the subset hash changes for the same session id. `state_update_handler.rs:413-420` then calls `add_session`. `collator/src/validator/impls/std_impl/mod.rs:100-123` finds the old session under the same id and bails. The error ends the collation manager and the process (`cli/src/node/mod.rs:394-397`).
- The slasher detects the changed set on a key block (`slasher/src/lib.rs:228-236`), compares session ids (`lib.rs:285-286`), and fails with `ensure!(session_changed, "validation session must change when validation set changes")` (`lib.rs:299-303`). Because the failing masterchain state is processed again after a restart, a node that reaches this check fails on every start (observed on the audited build).

## Who can trigger it

It needs two changes of the current validator set closer together than the spacing the collator enforces, which is at least `max_total_rounds` rounds after the previous switch (`finalize.rs:1470-1476`).

- Ordinary elections: only if the elected period is shorter than about `max_total_rounds` × round duration (about 365 s at the test rate). With an elected period of hours this does not happen in ordinary operation.
- Governance or master key: a direct write of parameter 34, or a change that makes the contract rotate a new set, shortly after another set change. A parameter-29 change resets the consensus genesis (`finalize.rs:1453-1463`) and restarts the spacing, so two set changes soon after it are also inside the window (inferred from the code; not run).
- A single validator operator or an external user cannot trigger it.

The outcome is network-wide and, at least on the audited build, not cured by restart.

## Suggested direction

We are not sure which layer should own the invariant. Options we see:

1. Keep the collator's replacement of a pending set, and make the consumers accept it: `add_session` could replace a registered session that has the same id but a different validator subset and has not validated any block yet, and the slasher could accept a set change without a session-id change when the replaced set never became active.
2. Make the session id change whenever the set changes, for example by always advancing `catchain_seqno` on a set change in `Original` mode. This touches block proofs (`block_proof_stuff.rs:398-411`), so it may need a capability gate.
3. Defer a second set change in the collator until the pending switch round has been reached.

A regression test that drives three set changes through `state_update_handler` and the slasher with the second and third inside `max_total_rounds` would cover all three options.

## What the audited line does

The node code is unchanged. The audited line relies on operating rules: an elected period of hours, no direct writes of parameter 34 near another set change, and no validator-set change soon after a parameter-29 change. Its CLI also refuses direct writes of parameters 32 through 37 (`set-param`, proposal generation and voting) unless an explicit flag is given (`fix(cli): require an explicit flag for direct validator set writes` ([`ac97a2e31d`](https://github.com/jouliene/tycho/commit/ac97a2e31d896ddb4e497c75e99c5ed49efcd969))). These rules reduce the chance of hitting the problem but do not fix it.

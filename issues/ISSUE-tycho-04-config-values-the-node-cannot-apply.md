# Design note: configuration values the node cannot apply (halt in v1.0.0; frozen governance with whole-dictionary admission)

## Summary

The config contract stores almost any value for almost any parameter, and v1.0.0 applies the stored dictionary to the next key block without checking it, so a value the node cannot use can halt every validator. The audited line instead rejects the whole stored dictionary at admission and keeps the previous configuration. This keeps blocks going, but the live runs below show that it freezes every later configuration change, validator-set rotation and elections until the bad value is repaired. If the repair comes after the next elected set's `unfreeze_at`, the elector never announces another election. The freezing is a consequence of the audit's admission change, not of v1.0.0. We are raising it as a design question and list the options we see.

## Affected version

v1.0.0, commit `0212f725` (config contract, elector and collator). The admission part concerns the audited line only: `collator/src/config_admission.rs` and `admit_config` in its `finalize.rs` do not exist upstream.

## Behaviour in v1.0.0 (read from source, one case observed)

- The master-key `CONFIG_OP_SET_PARAM` writes the value reference into the stored dictionary with no content check (`contracts/src/config.tolk:611-617`). When a voted proposal is executed, the contract checks the previous-value hash, mandatory parameters and the critical flag, but not the content (`config.tolk:516-548`).
- The collator parses the config account data as `BlockchainConfigParams` (`collator/src/collator/do_collate/finalize.rs:1009-1024`) and uses it as the new configuration (`finalize.rs:312-327`) without semantic validation.
- Observed on a four-validator v1.0.0 network: parameter 28 with `wu_used_to_import_next_anchor = 0` made all four validators panic with `attempt to divide by zero` at `collator/src/collator/mod.rs:1899` (the divisor of `saturating_div`). They repeated the panic after restart. Other malformed values, including the parameter-1 case below, were not run on v1.0.0.

## Behaviour with whole-dictionary admission (audited line, observed)

The audited collator runs one predicate (`validate_params_after`, executor `ParsedConfig::parse`, parameter-29 checks) over the whole stored dictionary at each config-account change. On failure it keeps the previous configuration and logs, for example:

```
rejecting config contract update: config param 1: cell underflow
```

Network: four validators, elected period 420 s, elections open 120 s and close 20 s before the end of a period, stakes held 60 s. Sequence: valid parameter-14 change, then a master-key write of an empty cell as parameter 1 (elector address), then another valid parameter-14 change, then wait for the next election (set S1), then a master-key repair with the original parameter 1. Two runs:

- Both runs: the first parameter-14 change took effect. Every later candidate was rejected by all four nodes with the line above, including the second parameter-14 change, the elector's new set in stored parameter 36, and the contract's own rotation of stored 36 into 34. The node kept the old set S0 past its `utime_until` (60 s in run 1, 22 minutes in run 2). Blocks never stopped and stored block ids matched on all nodes.
- Early repair, before S1's `unfreeze_at`: a key block followed 3 s later and activated the whole stored dictionary, including the stuck parameter-14 value and S1. The next election was announced 4 minutes later, and the set it elected took effect normally.
- Late repair, after S1's `unfreeze_at`: S1's stakes had already been returned at `unfreeze_at` although S1 never validated. After the repair the node switched to S1, the elector's `active_id` became 0, and no election was announced in the following five periods (35 minutes). Reinstalling the elector's own current code with `tool bc set-elector-code` was accepted by the config contract and changed nothing.
- While the configuration is frozen, `tool bc get-param --rpc` shows the active value, while `list-proposals` and `gen-proposal` read the contract's stored values, which are different.

## Elector mechanism (read from upstream source)

The relevant elector functions are the same in the audited line.

- On tick-tock, while `currentElection` exists, the elector only tries `conductElection` and `syncElectionWithVset`; it never calls `announceNewElection` (`contracts/src/elector.tolk:12-40`).
- `conductElection` sets `finished` (`contracts/src/elector-base.tolk:306`) and records a `PastElection` with `unfreezeAt = start + electedFor + stakeHeldFor` (`elector-base.tolk:342,350`).
- `syncElectionWithVset` clears `currentElection` only if that `PastElection` entry still exists (`elector-base.tolk:589-593`) and its hash is in the active parameter 34 or 36 (`elector-base.tolk:600-603`).
- `checkUnfreeze` releases any past election whose `unfreezeAt` has passed and that is not `activeId` (`elector-base.tolk:770-782`), and `unfreezeAll` deletes the entry (`elector-base.tolk:1104-1105`).
- So if the elected set does not appear in the active configuration before its `unfreezeAt`, the entry is gone, `currentElection` stays finished for ever, and no election starts again. We found no other way out except an elector code upgrade with a state migration. In v1.0.0 the network halts before it can get into this state, so this path matters only once admission keeps the network running.

## Who can trigger it

Only the master-key holder or a passed governance proposal can store such a value. In ordinary operation nothing triggers it. The CLI's `--raw-value` mode stores bytes as given. Its JSON mode parses the value into the typed parameter, but it does not run the node's predicate.

## The trade-off and options

Halting is loud and stops the network. Freezing keeps blocks going but is quiet: governance and rotation stop, an expired set keeps validating, and after a late repair it validates with no stake held. Reading the audited line's config contract also suggests that, with the default parameter 11 (`min_wins` 2 for normal and 4 for critical parameters), a repair by vote cannot pass while the frozen set is unchanged, because voting rounds advance only when the active parameter 34 changes. The master key is then the only practical repair. This was derived from code and not run.

Options, not mutually exclusive:

1. **Contract-side validation.** Reject in the config contract what can be checked there (decodability of known parameters, ranges, divisors). This cannot reproduce the full node predicate, but it stops most bad writes before they are stored.
2. **Per-parameter admission.** Admit the valid part of a stored dictionary and keep the previous value only for failing parameters, so that rotation and unrelated changes go on. Cross-parameter rules (parameter 9 mandatory list, parameter 29 versus 43) make "per parameter" hard to define, and the stored and active dictionaries would still differ.
3. **Elector recovery.** Let the elector clear a finished `currentElection` whose `PastElection` entry has already been released, so that elections restart after any late repair.
4. **Tooling.** Run the node predicate in the CLI before a change is submitted or voted on, and show the difference between stored and active values.

We would value the maintainers' view on whether halting or freezing is the intended failure mode, and on whether option 1 or 2 belongs in the protocol.

## What the audited line does

The admission described above is in the audited line. Its CLI runs the node predicate before `set-param`, proposal generation and voting (`fix(cli): check configuration changes against node admission before sending` ([`418e8d5a4b`](https://github.com/jouliene/tycho/commit/418e8d5a4b7d717aa112e990e2718ace54d650ab))). It also has a `check-config` command (`feat(cli): report whether nodes accept the stored configuration` ([`a008ee7dc5`](https://github.com/jouliene/tycho/commit/a008ee7dc555c3af5b19bc4cf68ce846388f748c))), and it refuses direct writes of parameters 32 through 37 unless an explicit flag is given (option 4). The elector has the recovery branch from option 3 (`fix(contracts): resume elections after a finished election's stakes were released` ([`ddfc918e14`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8))).

On a live four-validator network the CLI refused a malformed parameter 1 at all three entry points and the config contract's sequence number did not change. With the check overridden, the value was stored, all four nodes rejected it, and `check-config` exited non-zero. The elector cleared the stale election at the elected set's unfreeze time and went on holding one election per period, returning each set's stake at its unfreeze time, while the old set kept validating. A master-key repair after that produced a key block 3 s later: the latest elected set became active, the old set's stakes were released and recovered, and ordinary elections and rotations continued through a 20-minute soak. Not run: a repair that lands between a set's stake release and the end of the next election, in which the activated set validates without stake until the next rotation. The node behaviour itself is unchanged, so the operating rules remain: validate every change with the node predicate before submitting it; after each change confirm a new key block and the active value with `get-param --rpc`; treat any `rejecting config contract update` line as an incident to repair with the master key before the next elected set's `unfreeze_at`.

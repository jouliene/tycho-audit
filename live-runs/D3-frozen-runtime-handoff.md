# D3 frozen runtime handoff

**Status: complete; frozen RC2 runtime certification FAIL.** The release
build and four-validator bring-up passed. Parts A, B, D and F exposed
findings; Part C passed with the stated delivery limit, and Part E passed.
All six Part F misbehaviour modes ran for 15 minutes with both honest
RC2 and RC1 validators. The additional isolated 120- and 1,800-second
RC2 lag runs completed. All test networks were stopped; full node logs
and databases remain on the server under `<server-workdir>/net/`.

## Source and binaries

| Component | Revision / tag | SHA-256 |
| --- | --- | --- |
| Tycho node | `f1236188d`, `audited/v1.0.0-rc2` | `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7` |
| tycho-crypto | `60e754c`, `audited/v1.0.0-rc2` | Source library |
| tycho-types | `fe94c1e`, `audited/v1.0.0-rc2` | Source library |
| tycho-vm | `6237143`, `audited/v1.0.0-rc2` | Source library |
| cassadilia | `db9cc43`, `audited/v1.0.0-rc2` | Source library |
| Test-only misbehaving node | `e06ab0076`, branch `audit/y1-byzantine-testnode`, feature `byzantine-testnode` | `b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852` |
| Honest RC1 comparison node | `f9e3884c`, `audited/v1.0.0-rc1` | `95b81401dbd5d62857e184581d6a96ff98c2a5c3150686e68abbbb8235e94aba` |

The five clean checkouts in the user-designated `v2/work/rc2` workspace all have the RC2 tag. Earlier D3 checkpoints mislabeled the four sibling repositories as RC1 and shifted repository-to-commit names; this table and the D3 RESULT files correct that metadata. The frozen binary hash and measurements are unchanged.

## Scenario results

| Scenario | Result | Decisive numbers / evidence |
| --- | --- | --- |
| A — bring-up, restarts, transfers, elections, joiner | **FAIL** | Two key-block rotations at 35 and 86; joiner synced at MC 54 and 89; all four agreed on transfer balances. Clean-restart node 4 panic; three survivors MC 97→127 while node 4 was unavailable. Separate fresh-network `kill -9` restart passed: all four matched at MC 28 by +30 s and MC 36 by +60 s. |
| B — valid, invalid and voted governance | **FAIL** | Normal p40 proposal passed: two four-validator voting rounds, new vset at key block 185, effective p40 at key block 198 on all four RPCs. Critical master-key-removal proposal expired with zero votes; the master then signed a valid p14 effective at key block 285. The isolated invalid matrix completed: 91/92 candidates PASSed four-node rejection with unchanged active config and continued blocks; p0 is NOT_DELIVERED after two focused sends. A separate same-chain bookend exposed a governance availability failure: valid p14 effective at key block 5, malformed p1 rejected at MC8, then a second valid p14 CLI submission was followed by the same p1 rejection at MC13 on all four; p14 and config seqno stayed unchanged for 120 seconds while all four processed identical MC46. See `B-bookend-RESULT.md`; the failed network was stopped and all logs retained. Candidate non-key-block classification in the matrix is inferred from unchanged `getBlockchainConfig.seqno`, not direct header decode. |
| C — hostile inputs S1–S5 | PASS with delivery limit | S1 depth 30 passed: MC 61→147; depth 256 passed: MC 167→252. All four restarted and advanced MC 263→297; 303 common stored IDs matched. S2 shard and MC variants passed: MC 323→408 and 431→516; 437 and 552 common MC/shard IDs matched. S2 post-input restart passed: MC 545→579, 36/36 healthy queries, 621 matching stored keys. S3 passed: MC 615→700, archive 601 on all four, restart MC 716→750, fresh node downloaded archive 601 and retrieved the body transaction, 769 common stored keys matched among five nodes. S4 passed: p3/p5 effective by MC 767/771, full-burn transfer completed, eight fee-flow checks passed at MC 776–777, MC 783→869 then 878→912 after restart; 925 and 971 common stored keys matched. S5: 91 invalid candidates rejected by all four validators, config unchanged, blocks continued; p0 was not delivered to admission after two focused attempts. |
| D — catch-up, suspension, GC, cold boot, soak | **FAIL** | Item 1 PASS in both subcases: validator 4 stopped at MC24 before p34 change at key block35, resumed after MC37, matched all at MC38 in ~5 s with 40 common keys; nonvalidator node 5 stopped at MC70 before p34 change at key block86, resumed after MC88, matched all five at MC89 in ~5 s with 94 common keys. Item 2 PASS via E2: 30/120/360 s `SIGSTOP`, catch-up in 10.621/11.057/10.268 s, 565 common keys. Item 3 PASS: minimum stored MC 1→2 at MC102, validator 4 restarted and matched at MC104 in ~5 s, 108 common keys. Item 4 FAIL: cold node 5 panicked 6 s after boot following two rotations while node 1 was down; surviving three agreed at MC115. Item 5 PASS: 60 minutes, 60/60 transfers, MC6→1021 on all four, 1,065 common stored keys with zero mismatches; one one-block sequential-RPC sampling skew at minute34 resolved by minute35. |
| E — large state and external-message deduplication | **PASS** | On-chain account storage was 64,020 cells. E1: 100/100 non-aborted toggles; 8.33 mean/10 max transactions per occupied shard block, gas 1,057/tx, fees 0.205886883 coins, shard collation 1.483→64.723 ms mean, node CPU 2.515→9.111% of one core mean. Idle-baseline shard interval 60.276 s vs traffic 1.205 s is not a causal speedup. E2/E3: 179 unique BOCs with duplicate re-sends, exactly one transaction per hash, no missing/aborted targets or divergence among continuously running nodes; suspended node caught up after 30/120/360 s without restart, final 565 common stored keys matched. The network was stopped. See `E1-RESULT.md`, `E2E3-RESULT.md` and local compact evidence. |
| F — misbehaving validator and comparison | **FAIL** | Paired `far-future` runs showed RC2 mean RSS +32,604 KiB versus RC1 +645,128 KiB (19.8×) over 15 minutes, both live. Paired `forged-includes` passed liveness; both versions banned the test node after an early burst. Paired `download-flood` passed liveness under 82.4 million RC2 and 64.7 million RC1 small-point queries; all sampled payloads were 0 bytes, limiting E3 byte-cap claims. Paired `forged-witness` passed liveness at RC2 MC3→231 and RC1 MC3→229, with ten `InvalidPoint` events and ten bans per honest node in both; neither reached sustained capture, and 15-minute RSS slopes remained positive. Paired `block-signature-flood` runs both passed liveness at common MC3→257; 1,021 RC2 versus 13,802 RC1 invalid signatures reached verification across the three honest nodes (13.5×), with mean CPU 5.356% versus 6.070% of one core. The run did not directly count pre-verification drops or establish saturation of the 64/s peer limit. The 45-minute RC2 lag run found a consensus-participation failure: after 10/120/1,800 s stops, node 1 caught up in MC height (16 s after 1,800 s), but never produced another own point after 00:38:05 UTC; its final anchor was 237 versus peers' 9001, and it banned both honest peers for `QueryLimitReached`. The server runner's `PASS` checked height only; the manual verdict is FAIL. Paired `withhold` passed liveness at RC2 MC3→230 and RC1 MC3→231, with early test-peer bans on all honest nodes (RC2 nine each; RC1 five/eight/seven); the injector dispatcher counters stayed flat after minute zero. A fresh 120-second-only RC2 lag run caught up in 5 s and kept producing own points through round 3070, but immediately banned both honest peers for `QueryLimitReached`; the manual moderation verdict is FAIL. A fresh 1,800-second-only run passed rejoin: MC20→481 in 5 s, own points through round 9065, final common MC721/anchor 9005, and no honest-peer ban; attack queries resumed at high rate after `SIGCONT`. See `F-far-future-comparison-RESULT.md`, `F-forged-includes-comparison-RESULT.md`, `F-download-flood-comparison-RESULT.md`, `F-forged-witness-comparison-RESULT.md`, `F-block-signature-flood-comparison-RESULT.md`, `F-withhold-comparison-RESULT.md`, `F-lag-consensus-RESULT.md`, `F-lag120-RESULT.md`, and `F-lag1800-RESULT.md`. |

## F mode matrix (15 minutes per build)

| Test-only mode | RC2 honest-node result | RC1 honest-node result | What the run establishes |
| --- | --- | --- | --- |
| `far-future` | PASS liveness; MC3→233, mean RSS +32,604 KiB | PASS liveness; MC3→230, mean RSS +645,128 KiB | RC2 memory increase was 19.8× smaller; RC1 grew about 42 MiB/min while RC2 leveled after startup. |
| `forged-includes` | PASS liveness; MC4→232, five test-peer bans per honest node | PASS liveness; MC3→231, five bans per node | Early invalid-point burst was banned; sustained capture was not reached. |
| `forged-witness` | PASS liveness; MC3→231, ten test-peer bans per node | PASS liveness; MC3→229, ten bans per node | Early burst was banned; witness-specific sustained pressure was not reached. |
| `withhold` | PASS liveness; MC3→230, nine test-peer bans per node | PASS liveness; MC3→231, five/eight/seven bans | Three honest nodes kept producing after the test peer was banned and withheld points. |
| `download-flood` | PASS liveness; MC3→257, 82.4 million queries, 126.6% mean CPU | PASS liveness; MC4→258, 64.7 million queries, 130.0% mean CPU | Small-point queries kept both networks live; no 768 KiB or per-peer outbound-byte bound was tested. |
| `block-signature-flood` | PASS liveness; MC3→257, 1,021 invalid checks, 5.356% mean CPU | PASS liveness; MC3→257, 13,802 invalid checks, 6.070% mean CPU | RC1 performed 13.5× as many invalid checks; pre-verification drops and 64/s saturation were not measured. |

The test-only binary is separate from the frozen build. Each row has its
own committed comparison RESULT and compact per-minute evidence under
`v2/runs/d3/F-evidence/`. The additional lag experiments have a separate
FAIL finding below. Short positive RSS slopes in some modes do not prove
indefinite flat memory.

The remaining RY1 sketches are **NOT RUN with this binary**: it cannot
isolate one honest peer's UDP, force a head–TKA gap, create 768 KiB point
payloads, schedule the E5 forgotten-epoch anchor link at a set change, or
construct the requested changing-validator-set topology in the default
F network. The permitted telemetry lacks per-peer outbound bytes, so the
2 MiB/s cap itself is unmeasured. The task environment also prohibits
the privileged packet-filter setup suggested for one RY1 experiment.

## Operator bring-up procedure

Build with `remote-cargo.sh v2/work/rc2 rc2 tycho 'TYCHO_BUILD_PROFILE=release just build'`. On the server, use the binary at `<server-workdir>/target/rc2/release/tycho` and confirm its SHA-256 above. Run `v2/runs/d3/prepare-network.sh` through `remote-sh.sh` with `D3_SLUG=rc2`, a fresh `D3_RUN`, `D3_GLOBAL_ID=-20261128`, and `D3_MODE=election`. The script makes server-local copies of the repository's init/gen-network scripts and adds `--allow-legacy` to their wallet generation calls; this changes no Rust code or release binary. It sets the giver to 1,000,000 tokens, generates a valid master key, sets the genesis `global_id` and `config_public_key`, deletes `minter_public_key` because param 2 is absent, configures 180-second elections and short proposal TTLs, generates four nodes, adds `legacy_wallet=true` to election configs, binds all node, RPC and metrics ports to loopback, and starts four nodes with the release binary. Then start the four repository `scripts/elect-node.sh` clients using `TYCHO_BIN_PATH` pointing to that same binary. Their first stakes were observed on the embedded elector (total 120,000 tokens). Full operator command shape and precise edits are in the committed script and `A-bringup-RESULT.md`.

## Failures and log locations

**Finding — clean validator restart after two rotations.** At 17:43:25 UTC, all four nodes were at MC 97. Validator 4 was cleanly stopped for 60 seconds; the other three reached MC 112. After restart, node 4 panicked at 17:44:26 UTC in `consensus/src/dag/dag_round.rs:104:65`: `1 peers is not enough to run consensus for Round(4)`. It never offered a working control endpoint at +30 or +60 seconds; nodes 1–3 reached MC 119 and 127 with matching sampled block IDs. See local `v2/runs/d3/{A-restart-RESULT.md,restart-term-node4.tsv,a4-failure-log-summary.txt}`. Full logs from **all five nodes** remain on the server at `<server-workdir>/net/d3-rc2-main-a4/node[1-5].stdout.log` and `node[1-5].log.*`. The scenario was stopped; no `tycho` process remained.

**Finding — governance unavailable after an invalid candidate.** On
`d3-rc2-b-bookend-a1`, the valid p14 before p1 took effect at key block 5. All
four rejected malformed p1 at MC8. The CLI returned a hash for a second valid p14
submission, but all four rejected the same p1 again at MC13; p14 and config
seqno did not change over the next 120 seconds. They continued through a
common MC46 block. See local `v2/runs/d3/B-bookend-*` and full four-node logs
under `<server-workdir>/net/d3-rc2-b-bookend-a1/`. The network was stopped.

**Finding — cold boot after two rotations with first bootstrap peer down.**
On `d3-rc2-d4-cold-a1`, validators changed at key blocks 35 and 86 and all
four agreed at MC88. Node 1, the first configured bootstrap peer, was stopped
before a fresh node 5 booted from an empty DB. The new node timed out on a
key-block-ID download and panicked at 22:19:59 UTC in
`consensus/src/dag/dag_round.rs:104:65`:
`1 peers is not enough to run consensus for Round(4)`. Its journal does not
identify the endpoint of the timed-out request. Nodes 2–4 remained in agreement
through MC115; node 5 never offered control status. See local
`v2/runs/d3/D4-cold-boot-RESULT.md` and compact `D-evidence/d3-rc2-d4-cold-a1/`.
Full five-node logs are at
`<server-workdir>/net/d3-rc2-d4-cold-a1/part-d/d4-cold-joiner/logs-failure/`.
The network was stopped.

**Finding — lagging honest validator syncs blocks but leaves consensus.**
On `d3-f-rc2-download-flood-lag-a1`, honest node 1 caught up after 10, 120
and 1,800 second `SIGSTOP` intervals without restart. After the first resume,
it banned honest nodes 2 and 3 for `QueryLimitReached`. Its last own point
was round 241 at 00:38:05 UTC. At minute 45 its MC697 block ID matched its
peers, and the final immediate check matched MC700, but its last anchor was
237 while theirs was 9001. Full four-node logs and databases:
`<server-workdir>/net/d3-f-rc2-download-flood-lag-a1/`; local compact evidence:
`v2/runs/d3/F-evidence/d3-f-rc2-download-flood-lag-a1/` and
`F-lag-consensus-RESULT.md`. The network stopped. The first 10-second pause
already caused the ban/stall, so the later pauses were not independent tests
of consensus rejoining. In the fresh 120-second-only run
`d3-f-rc2-download-flood-lag120-a1`, node 1 caught up from MC20 to
MC50 in 5 seconds and kept producing own points through round 3070
(final MC233 matched all three). Its persistent journal nonetheless
banned honest nodes 2 and 3 for `QueryLimitReached` within 0.55 seconds
of `SIGCONT`, until the next day. See `F-lag120-RESULT.md`, compact
`F-evidence/d3-f-rc2-download-flood-lag120-a1/`, and full four-node
logs under the matching server path. The network stopped. The separate
fresh 1,800-second-only run `d3-f-rc2-download-flood-lag1800-a1` passed
rejoin: after `SIGCONT` at 03:57:07 UTC, node 1 caught up from MC20 to
MC481 in 5 seconds, continued making own points through round 9065,
and finished with all three nodes at the same MC721 block ID and anchor
9005. Its final persistent journal had no `QueryLimitReached` or ban
event. The test node sent 77.2 million download queries after minute 31;
while node 1 was stopped, the rate fell to about 204/minute. See
`F-lag1800-RESULT.md`, compact
`F-evidence/d3-f-rc2-download-flood-lag1800-a1/`, committed
`F-lag1800-live-*` checkpoints, and full four-node logs under the
matching server path. The network stopped.

Setup attempts `d3-rc2-main-a1` through `a3` stopped before any node started: repository scripts omitted the new explicit legacy-wallet choice; the init script set a minter key while param 2 is absent; and the old 1,000,000,000-token giver made the genesis supply exceed the measured election participant envelope. The corrected `a4` network started. Release build log: `<server-workdir>/build/d3-rc2-release.log`.

## Soak: block heights and RSS

D5 ran for 60 minutes on `d3-rc2-d5-soak-a1` (global ID `-20261207`). All 60 transfers succeeded, all 244 status samples succeeded, and the final comparison found 1,065 common stored block keys with no mismatch. The only unequal minute-head sample was minute 34: node 1 had MC580 while nodes 2–4 had MC581; all agreed at minute 35. RSS is in KiB.

### Masterchain height each minute

| Minute | Node 1 | Node 2 | Node 3 | Node 4 |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 6 | 6 | 6 | 6 |
| 1 | 22 | 22 | 22 | 22 |
| 2 | 39 | 39 | 39 | 39 |
| 3 | 56 | 56 | 56 | 56 |
| 4 | 73 | 73 | 73 | 73 |
| 5 | 90 | 90 | 90 | 90 |
| 6 | 107 | 107 | 107 | 107 |
| 7 | 124 | 124 | 124 | 124 |
| 8 | 141 | 141 | 141 | 141 |
| 9 | 158 | 158 | 158 | 158 |
| 10 | 175 | 175 | 175 | 175 |
| 11 | 191 | 191 | 191 | 191 |
| 12 | 208 | 208 | 208 | 208 |
| 13 | 225 | 225 | 225 | 225 |
| 14 | 242 | 242 | 242 | 242 |
| 15 | 259 | 259 | 259 | 259 |
| 16 | 276 | 276 | 276 | 276 |
| 17 | 293 | 293 | 293 | 293 |
| 18 | 310 | 310 | 310 | 310 |
| 19 | 327 | 327 | 327 | 327 |
| 20 | 344 | 344 | 344 | 344 |
| 21 | 361 | 361 | 361 | 361 |
| 22 | 378 | 378 | 378 | 378 |
| 23 | 395 | 395 | 395 | 395 |
| 24 | 412 | 412 | 412 | 412 |
| 25 | 428 | 428 | 428 | 428 |
| 26 | 445 | 445 | 445 | 445 |
| 27 | 462 | 462 | 462 | 462 |
| 28 | 479 | 479 | 479 | 479 |
| 29 | 496 | 496 | 496 | 496 |
| 30 | 513 | 513 | 513 | 513 |
| 31 | 530 | 530 | 530 | 530 |
| 32 | 547 | 547 | 547 | 547 |
| 33 | 564 | 564 | 564 | 564 |
| 34 | 580 | 581 | 581 | 581 |
| 35 | 597 | 597 | 597 | 597 |
| 36 | 614 | 614 | 614 | 614 |
| 37 | 631 | 631 | 631 | 631 |
| 38 | 648 | 648 | 648 | 648 |
| 39 | 665 | 665 | 665 | 665 |
| 40 | 682 | 682 | 682 | 682 |
| 41 | 699 | 699 | 699 | 699 |
| 42 | 716 | 716 | 716 | 716 |
| 43 | 733 | 733 | 733 | 733 |
| 44 | 750 | 750 | 750 | 750 |
| 45 | 767 | 767 | 767 | 767 |
| 46 | 784 | 784 | 784 | 784 |
| 47 | 801 | 801 | 801 | 801 |
| 48 | 818 | 818 | 818 | 818 |
| 49 | 835 | 835 | 835 | 835 |
| 50 | 852 | 852 | 852 | 852 |
| 51 | 868 | 868 | 868 | 868 |
| 52 | 885 | 885 | 885 | 885 |
| 53 | 902 | 902 | 902 | 902 |
| 54 | 919 | 919 | 919 | 919 |
| 55 | 936 | 936 | 936 | 936 |
| 56 | 953 | 953 | 953 | 953 |
| 57 | 970 | 970 | 970 | 970 |
| 58 | 987 | 987 | 987 | 987 |
| 59 | 1004 | 1004 | 1004 | 1004 |
| 60 | 1021 | 1021 | 1021 | 1021 |

### Resident memory every five minutes (KiB)

| Minute | Node 1 | Node 2 | Node 3 | Node 4 |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 118316 | 122080 | 123496 | 120820 |
| 5 | 141476 | 138544 | 144404 | 144016 |
| 10 | 157280 | 153132 | 157588 | 157484 |
| 15 | 143324 | 141444 | 148160 | 148072 |
| 20 | 161424 | 161232 | 162284 | 160000 |
| 25 | 149268 | 155316 | 153352 | 150916 |
| 30 | 159960 | 163112 | 164892 | 166708 |
| 35 | 160484 | 155028 | 159040 | 155124 |
| 40 | 158500 | 159364 | 155892 | 162576 |
| 45 | 159896 | 165060 | 165728 | 172196 |
| 50 | 163136 | 168328 | 162144 | 166848 |
| 55 | 171288 | 171848 | 160800 | 169048 |
| 60 | 166948 | 167452 | 169468 | 171332 |

The repeated warnings and journal errors, including the periodic slasher `not initialized` error, are counted in `v2/runs/d3/D5-soak-RESULT.md`. Full logs and databases remain on the server at `<server-workdir>/net/d3-rc2-d5-soak-a1/`; the network stopped with no Tycho process remaining.
## Follow-up (D3b)

D3b steps 9–13 and 1–4, 6–7 are complete (step 5 skipped as allowed;
step 8 is in `v2/reviews/D3b-step8-voted-repair.md`). The original D3 lag
finding and independent 120-second and 1,800-second repeats are in
`v2/runs/d3/F-lag-consensus-RESULT.md`, `F-lag120-RESULT.md`, and
`F-lag1800-RESULT.md`. Result files: `D3b-F-step9-RESULT.md`,
`D3b-F-step10-RESULT.md`, `D3b-F-step11-RESULT.md`,
`D3b-F-step12-13-RESULT.md`, `D3b-R-restart-RESULT.md`,
`D3b-B-step7-RESULT.md`. All D3b networks were stopped; their databases
were deleted after recording, logs and `d3b*` evidence directories remain
under `<server-workdir>/net/<run>/` and `<server-workdir>/scratch/d3b-f-recovery-a1/`.

### Frozen validator

| Run | Binary | Pause | Misbehaving node present | Bans on resumed node | Bans on peers | Own points after resume |
| --- | --- | ---: | --- | --- | --- | --- |
| `d3b-f-rc2-p2-a1` | rc2 | 2 s | No | None | None | Yes; own point round 627, anchor 625 versus 625 on peers |
| `d3b-f-rc2-p5-a1` | rc2 | 5 s | No | None | None | Yes; own point round 630, anchor 625 versus 625/625/629 on peers |
| `d3b-f-rc2-p10-a1` | rc2 | 10 s | No | Node 3, 24 h, `Broadcast` limit | None | Yes; own point round 644, anchor 637 versus 637/637/641 on peers |
| `d3b-f-rc2-p20-a1` | rc2 | 20 s | No | Node 3, 24 h, `Broadcast` limit | None | Yes; own point round 680, anchor 677 versus 677/677/677 on peers |
| `d3b-f-base-p10-a3` | upstream v1.0.0 | 10 s | No | None | None | Yes; own point round 648, anchor 645 versus 645/645/645 on peers |
| `d3b-f-base-p20-a1` | upstream v1.0.0 | 20 s | No | None | None | Yes; own point round 682, anchor 677 versus 677/677/677 on peers |
| `d3b-f-base-p10-a4` | upstream v1.0.0 | 10 s | No | Nodes 2 and 4, 24 h, `Broadcast` limit | None | Yes; own point round 639, anchor 637 versus 637/637/637 on peers |
| `d3b-f-rc2-shortban-a1` (step 12) | rc2, `query_limit_reached` ban 2 min | 10 s | No | **All three peers**, 2 min | None | **No for 2 min** (own point stuck at 144, anchor 141 vs peers 289→485); first own point 0.8 s after the bans expired; then equal to peers |
| `d3b-f-rc2-shortban-flood-a1` (step 12) | rc2, 2 min ban | 10 s on node 1, then 10 s on node 2 | Yes (node 4 `download-flood`) | node 1: none; node 2: node 3, 2 min | None | Yes, both |
| `d3b-f-rc2-two-a1` (step 13) | rc2 default | 10 s, nodes 1 and 2 at once | No | None | None | Yes; blocks paused only during the freeze |
| `d3b-f-rc2-two-a2` (step 13) | rc2 default | 10 s, nodes 1 and 2 at once | No | None | None | Yes |

The shortest **observed** triggering pause among 2/5/10/20 seconds, each
tested once, was 10 seconds. The 20-second pause also triggered a ban;
2 and 5 seconds did not. The misbehaving node is unnecessary for a false
honest-peer ban. None of these four clean runs reproduced permanent loss
of own-point production. See `v2/runs/d3/D3b-F-step9-RESULT.md` and its
compact evidence. The post-`SIGCONT` timing is consistent with a receive
burst, but queueing itself has not yet been measured. The bucket and ban
path is at `consensus/src/intercom/core/bcast_rate_limit.rs:40-49,142-151`,
`consensus/src/intercom/core/query/token_bucket.rs:23-32`,
`consensus/src/intercom/core/responder.rs:174-194`, and
`consensus/src/moderator/config.rs:191-200`.

**Upstream v1.0.0 also reproduces the false ban:** one 10-second repeat
banned two honest peers; the first 10-second and one 20-second run did not
ban anyone. See `v2/runs/d3/D3b-F-step10-RESULT.md`. The first two upstream
preparation attempts failed
before nodes started because the D3 rc2 operator script added
`--allow-legacy` and removed `minter_public_key`; the corrected script
branches for the upstream CLI and genesis format.

**Recovery (step 11): restart alone does not help; manual unban does.**
On the persisted D3 flood-lag network (node 4 the test-only
`download-flood` node; node 1 stalled since 00:38:05 UTC after three
pauses, banning honest nodes 2 and 3 and node 4 until the next day), node
1's `dump-bans` listed all three bans after its first boot (04:55:08 UTC)
and again after a clean restart (04:57:30). In 120 s after each boot it
produced no own point and had no anchor metric, while its MC height
matched the peers. `node mempool unban --peer-id <id>` for the two honest
peers at 04:59:55, without a restart, gave its first own point at
04:59:56.871 (1.9 s later); its anchor equalled the peers' at the next
sample (10133, +16 s) and at +180 s (10693). No peer had banned node 1, so
nothing was needed on their side. Command sequence on the stalled
validator: `tycho node mempool dump-bans --control-socket <sock>`, then
`tycho node mempool unban --peer-id <honest peer> --control-socket <sock>`
for each honest validator in the list, then verify new `produced point`
lines and `tycho_mempool_last_anchor_round`. Limits: the test-only node was
present and the stall followed three pauses; in clean step 9–10 runs a
single false ban did not stall the node, so a clean repeat would not show a
stall. See `v2/runs/d3/D3b-F-step11-RESULT.md` and
`D3b-F-evidence/d3b-f-recovery-a1/`. The harness stopped the network and
deleted that run's databases; its logs remain on the server.

**Correction to step 9:** the full stall is reproducible on a clean rc2
network. In `d3b-f-rc2-shortban-a1` the first 10 s pause made node 1 ban
all three peers (`query limit reached tag=Broadcast` 0.3–0.4 s after it
resumed) and stop producing own points while its MC height kept up; with
the default policy this is a 24-hour loss of the validator.

**Configuration mitigation (step 12): works.** The ban table is
`mempool.bans` in the node config (`cli/src/node/config.rs:170,263-270`);
it must list every event tag (`consensus/src/moderator/config.rs:101-118`),
each duration must be strictly above 1 minute (`config.rs:160-173`, so
"1m" is rejected) and the journal TTL must cover the longest ban
(`config.rs:33-44`). Fragment used on all four nodes:
`"mempool":{"bans":{"bad_query":{"duration":"5m"},"query_limit_reached":{"duration":"2m"},"point_integrity_error":{"duration":"24h"},"replaced_point":{"duration":"24h"},"ill_formed_point":{"duration":"24h"},"invalid_point":{"duration":"24h"},"forked_point":{"duration":"30m","toleration":{"duration":"24h","count":3}},"evidence_no_inclusion":{"duration":"24h","toleration":{"duration":"24h","count":5}}}}`
(only `query_limit_reached` differs from the defaults). The stalled node
returned by itself when the bans expired (2 min 1 s stall). With the
`download-flood` node present for 12 minutes on the same configuration, the
flood was still soft-limited (node 1: 17.8 million `download soft`
rejections), was never banned, node RSS stayed between 131 and 160 MiB with
no trend, and MC9 → MC207 continued on all four with 221 matching keys.

**Two of four frozen at once (step 13):** in two runs, blocks paused only
during the 10 s freeze (no quorum) and continued immediately after it; no
node logged `query limit reached`, no bans, so the step 11 procedure was
not needed. See `v2/runs/d3/D3b-F-step12-13-RESULT.md`.

**Status of the frozen-validator item:** the false ban is upstream
behaviour (step 10) and can take a validator out of consensus for the ban
duration after a pause of 10 s; with the default 24 h policy that is a
FAIL for availability. Operational mitigations exist and were shown:
`node mempool unban` per honest peer (step 11), or a short
`query_limit_reached` ban in the node config (step 12). A code fix
(counting broadcasts that queued during a pause differently, or not
banning on the first hard limit) is for upstream.

### Restart

**New finding, upstream and rc2: the network halts permanently at a
validator-set key block that arrives before the previous one's scheduled
switch round.** With the D3 parameters (180 s elections, 3.32 rounds/s,
switches spaced ≥1,210 rounds) this is the third validator-set key block,
about 7.5 minutes after genesis, with no restart or fault at all. rc2
(`d3b-r-rc2-out-a1`): key block MC132 kept switch round 1819; 18 s later
nodes 2–4 exited with `validation session must change when validation set
changes` (`slasher/src/lib.rs:293-312`); node 1 was left alone at MC136;
restarting all four made nodes 1–3 exit again with the same error.
Upstream (`d3b-r-base-third-a1`): key block MC130 kept switch round 1823;
20 s later all four exited with `validator session already exists:
(-1:8000000000000000, (1823, 1823))`
(`collator/src/validator/impls/std_impl/mod.rs:118-123`). Cause: the
collator keeps the pending switch round when it replaces a set that has not
started (`collator/src/collator/do_collate/finalize.rs:1567-1570`), so the
session id `(catchain_seqno, vset_switch_round)`
(`slasher-traits/src/validator.rs:17-26`) does not change while parameter
34 does. Reachable whenever validator-set changes come faster than about
1,210 rounds (≈365 s here). See `v2/runs/d3/D3b-R-restart-RESULT.md`.

| Run | Binary | Round at stop | Key blocks so far | Result |
| --- | --- | ---: | ---: | --- |
| `d3b-r-base-win-a1` | upstream v1.0.0 | 1020 (window end 1213) | 2 (MC35, MC86) | **Panic** on start, `dag_round.rs:104:65` `1 peers is not enough … Round(4)`, first attempt — same as D3 |
| `d3b-r-rc2-win-a1` start 1 | rc2 | 1013 | 2 (MC35, MC86) | Panic (local anchor 1005) |
| same, start 2 (network round 1618) | rc2 | — | 2 | Panic (node had synced to MC101, local anchor 1197 < 1213) |
| same, start 3 (network round 1658) | rc2 | — | 2 | **Started** (local anchor 1625); 1,562 own points to round 3223, MC260 ID equal, all four at MC269 / anchor 3217 |
| `d3b-r-rc2-out-a1` | rc2 | — | 3 (MC36, 86, 132) | **Network halted** at the third key block before any restart (finding above) |
| `d3b-r-base-third-a1` | upstream v1.0.0 | — | 3 (MC35, 86, 130) | **Network halted**, all four exited |
| `d3b-r-rc2-out-a2` R1 (10 s after key block) | rc2, 420 s elections | 4633 | 4 | PASS: caught up 3 s, own point +0.6 s, 435 keys equal |
| same, R2 (59 rounds before switch 6188) | rc2 | 6129 | 5 | PASS: 3 s, +0.7 s, 566 keys equal |
| same, R3 (node 1, first bootstrap peer) | rc2 | 6460 | 5 | PASS: 3 s, +0.6 s, 595 keys equal |
| same, R4 `kill -9` | rc2 | 6789 | 5 | PASS: 3 s, +0.6 s, 622 keys equal |
| same, R5 all four, 30 s down | rc2 | 7119 | 5 | PASS: all advanced in 12 s, 139 own points each, 643 keys equal |
| same, R6 cold node 5, node 1 down | rc2 | 7358 | 6 | PASS: synced in 12 s; 662 keys equal on all five |

Explanation confirmed, with one correction. `Engine::pre_run` uses
`max(last DB round, top-known anchor of the node's locally applied
masterchain state)` as the DAG top (`consensus/src/engine/impl_.rs:120-142`);
below `genesis + max_total_rounds()` (1210) `DagFront::fill_to_top` builds
every round from genesis (`consensus/src/dag/front.rs:77-103`), and after
the second validator-set key block round 4 maps to the one-peer genesis
pseudo subset (`peer_schedule/epoch_starts.rs:40-52`), so
`dag_round.rs:104` panics. Correction: what matters is the restarting
node's own local anchor, not the network round — each start syncs a few
blocks before the mempool starts, so a crash-looping node gets out by
itself once its local anchor passes the window (three starts here).
Upstream behaves identically.

Bound: 3.32 rounds/s, so 1,210 rounds = 364 s. The panic needs the second
validator-set key block before `genesis + 1210`, i.e. an elected period
E < about 217 s (`2E − 70 s < 1210 × 0.30 s`); with E of hours the round
duration would have to be tens of seconds — not reachable by elections. A
p29 change resets the genesis (`finalize.rs:1553-1564`) and reopens the
window only if two validator-set key blocks follow within about 1,210
rounds and a validator restarts in those minutes; two set changes that
close together cause the halt above anyway.

**Part A status: still FAIL**, now for the halt (upstream; permanent;
reachable only with validator-set changes less than ~1,210 rounds apart).
The restart panic itself and the Part D item 4 cold-boot panic are upstream
and unreachable with production elected periods; outside the window every
restart type and the cold boot passed. Databases of the D3b-R runs were
deleted; logs and `d3b/` evidence remain on the server, compact evidence in
`v2/runs/d3/D3b-R-evidence/`.

### Governance

Fresh rc2 election networks, elected period 420 s (180 s would halt at the
third set key block, see Restart). Sequence: valid p14 → malformed p1
(empty cell) → valid p14′ → next election S1 → master-key rewrite of p1.

| Step | MC height | Outcome |
| --- | ---: | --- |
| Early run `d3b-g-rc2-early-a2`: valid p14 +1 | 38 | Active (key block 38) |
| malformed p1 | 39 | Rejected by all four (`config param 1: cell underflow`); active p1 unchanged, stored p1 malformed |
| valid p14′ (+2) | 40 | Stored, rejected again at MC40, **not active** |
| election S1 closes, contract stores p36 | 148 | Candidate rejected; elector `finished=true`; node active 36 stays empty |
| contract rotates stored 36 → 34 | 154 | Rejected; node keeps S0 past its `utime_until` (07:03:06); blocks continue |
| **early repair** (S1 since + 60 s, before `unfreeze_at`) | 170 → 171 | Key block 171 in 3 s: p1 repaired, p14′ active, **S1 active**, elector active_id = S1 |
| next election | 239 → 273 | Announced 07:08:10; S2 active at key block 273 |
| one more valid p14 (+3) | 274 | Active |
| Late run `d3b-g-rc2-late-a1`: same up to | 39–154 | Same four rejections |
| stuck period | 156–526 | S0 22 min past its term; no election announced; S1 stakes returned at its `unfreeze_at` (07:28:42) without S1 ever validating |
| **late repair** (`unfreeze_at` + 2 periods) | 526 → 527 | Key block 527: S1 (expired) active, p14′ active; elector `active_id = 0`, no past elections |
| three periods after repair | 527–884 | **No election** |
| `set-elector-code` with the same code | 884 | Accepted (config seqno 4 → 5), no effect |
| two more periods | 884–1120 | **No election**; blocks continue; 1,064 keys equal on all four |

The four predictions of `v2/reviews/D3b-step8-voted-repair.md`: (1) S1 never
active while stuck, S0 kept, no new election — CONFIRMED; (2) early repair
switches to S1 and elections resume — CONFIRMED; (3) late repair leaves the
elector without elections — CONFIRMED; (4) recovery by `SET_ELECTOR_CODE`
— NOT DEMONSTRATED (same-code reinstall did nothing; new code or upgrade
arguments not tried). `tool bc get-param --rpc` shows the ACTIVE config;
the contract's stored dictionary (what `list-proposals` / `gen-proposal`
read) is not shown by any single-parameter CLI command. Step 8 (repair
without the master key) is answered in `v2/reviews/D3b-step8-voted-repair.md`.

Operator recovery procedure: after every change confirm a new key block and
the value with `get-param --rpc`; on any `rejecting config contract update`
line, rewrite the bad parameter at once with the master key (`set-param
[--raw-value] N <last active value>`), which also activates the valid
changes stuck behind it; do it before the first post-change election's
`unfreeze_at` (`elect get-state`, `past_elections`), or the elector stops
holding elections for good.

**Part B status:** all-or-nothing admission confirmed as intended (the D3
bookend expectation was wrong as written); master-key recovery PASS; the
late-repair elector stall is an open FAIL (no recovery demonstrated). See
`v2/runs/d3/D3b-B-step7-RESULT.md` and `D3b-G-evidence/`.

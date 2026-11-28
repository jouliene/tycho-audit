# D2 hostile-input live-network handoff

## Scope and result

All five scenarios were replayed on private four-validator loopback networks on the test server. Baseline was the D1 copy of upstream Tycho v1.0.0 (`d1-base`, source commit `0212f7255ea9633c8bc9451fe3cf8c1af554e880)); audited was integrated round-2 `i2`. The release binary SHA-256 values are in binary-sha256.txt (`runs/d2/binary-sha256.txt`, working archive, not published). Server access used only `v2/bin/remote-sh.sh`, which pins commands and child processes to cores 0–15. All node ports were loopback. Source and databases stayed under `<server-workdir>` on the server. No product code changed, no push occurred, and the final `pgrep -u "$USER" -ax tycho` returned no processes.

The table reports sampled masterchain (MC) heights after the hostile input; an unavailable control endpoint is recorded as such, rather than interpreted as a measured height. A stored-block comparison used all common MC heights on each audited run. Each scenario had at least 5 minutes of post-input observation and a 2-minute post-restart observation. S3 was observed longer to reach the archive failure.

| Scenario | Baseline outcome | Audited outcome | Conclusion |
| --- | --- | --- | --- |
| **S1 — shared-subtree libraries** | Bounded depth 30, broadcast to all four RPCs: all four sampled tips held at MC 12 for about 45 s; node 1's local MC 12→13 collation gap was 45.071 s. Then all four advanced MC 12→99 in 302 s. After restart MC 114→148 in 121 s, with 155/155 common IDs matching. Full depth 256 on a separate fresh network: all four stayed alive at MC 10 for 301 s; the last collated MC block was 10. After restart all four processes remained alive but every control status failed throughout 121 s; no new block was observed. | Both funded masterchain addresses received the same StateInit messages via all four RPCs. Neither message produced a destination transaction. Depth 30: MC 16→102 in 302 s, no sampled height skew. Depth 256: MC 111→196 in 303 s, at most one-block sampling skew. After restart all four were responsive by the second sample and advanced MC 206→236; 239 common stored IDs matched. | **Confirmed end to end.** A bounded input caused a visible temporary network-wide pause; full depth stopped observable block production. The audited network omitted both inputs and advanced. The first bounded one-RPC trial had only a 54.49 s *local* collation gap while other validators advanced, so it is not used as network-halt evidence. |
| **S2 — 8-bit masterchain `addr_var` destination** | Shard source: all four exited at shard candidate 2 with `cannot add VarAddr to router statistics`; no process survived the 301 s sample, and all four repeated the error after restart. MC source: all four exited at MC candidate 10 with `addr_var is not supported`. After restart nodes 1–3 repeated that error; node 4 remained a process without a working control endpoint or advancement for 121 s. | Both source variants were included in successful destination transactions that activated the funded source accounts. The single send action failed with result code 36, `messages_created=0`, `out_msg_count=0`, and the transaction was aborted. Shard run: MC 13→98 in 302 s, then 106→140 after restart; 143 common IDs matched. MC run: MC 15→100 in 302 s, then 110→144 after restart; 147 common IDs matched. | **Confirmed end to end** for both source workchains. Action failure is verified by decoded transaction BOCs, not inferred only from liveness. |
| **S3 — 450-leaf compressible external body** | A funded `ACCEPT` account activated, then accepted the 56,461-byte body in a successful transaction. MC 24→109 over the first 303 s. Archive 1 was scheduled at MC 101; at MC 201, nodes 1–3 exited with `Suspicious compression ratio detected: compressed size: 5542, decompressed size: 61449` (11.09×). Node 4 stayed at MC 200 without advancing. After restart all four failed storage initialization: `failed to sync blob storage state on init`, caused by the same ratio. | The same two messages succeeded. MC 22→107 in 302 s. Archive 1 committed on all four nodes (about 189 KB each); after restart MC 124→158 in 121 s. A new fifth node with a new key and empty DB downloaded archive 1 from a peer, matched validator 1 at MC 178 with the same block ID, and returned the large body's destination transaction through its own RPC. All common stored MC IDs matched. | **Confirmed end to end.** The first archive commit runs asynchronously; its error reached the baseline strider at the *second* archive switch, MC 201. The audited archive was served to a fresh joiner. |
| **S4 — fee burning and recovery** | p3 was set to the giver's MC address. With p5 at 1/2, one base transfer did **not** halt: MC 26 imported 1,006,666,718 including 1,000,000,000 shard creation reward, burned 8,333,407 total, and retained 1,666,690 in the fee pool; MC 29→114 over 303 s. p5 was then validly changed to 1/1 at key block 125. The next base transfer produced shard block 9 with 6,666,718 fees beyond creation reward. All four exited at MC candidate 136 with `underlying integer is too large to fit in target type`; all four repeated that error after restart. No node survived either observation window. | The same p3 and full-burn p5 became effective at key blocks 11 and 21. The base transfer completed. MC 31→119 in 309 s; after restart all four became responsive by the second sample and advanced MC 127→158. All 161 common stored IDs matched. For consecutive MC 28–29, value-flow conservation, fee-pool conservation, collected/recovered fee equations, and global-balance equation all checked true. MC 29 burned 6,666,718 shard fees plus 10,000,097 MC fees; `recovered=2,700,000,000`, pool stayed zero, and global balance rose by 2,683,333,185. | **Confirmed end to end** with a valid full-burn fraction. The 1/2 trial did not underflow because net MC fees exceeded the burned shard share; it is retained as a boundary finding. |
| **S5 — invalid config admission** | Only p28 zero divisor was tested. All four panicked at MC 15, shard candidate 2, in `collator/src/collator/mod.rs:1899:46: attempt to divide by zero`; all were down for 302 s. After restart nodes 1–3 panicked again; node 4 remained a process without a working control endpoint or advancement for 121 s. | All four rejected p28 `wu_used_to_import_next_anchor=0` at MC 10, p36 duplicate validator key at MC 170, and p36 two-member masterchain subset at MC 279. Config was unchanged and these blocks were not key blocks. Post-candidate five-minute heights were respectively MC 22→108, 174→259, and 283→369; all nodes stayed alive. Restart checks advanced MC 114→148 for p28 and 378→412 for the subset case. Valid p36 became effective at key block 274; valid p14 reward +1 became effective at key block 428, and MC 429 used the new reward 1,700,000,001. All 439 stored MC IDs matched. Mean MC spacing was 3.635 s before the p28 candidate and 3.535 s while it was pending. | **Confirmed end to end.** The audited master-key CLI path worked; no CLI delivery blocker occurred. |

## Exact replay commands and input locations

These are the commands used through the D2 scripts. Run names in the tables are unique; do not rerun `prepare-network.sh` into an existing directory. `D2_RESET_ZERO=1` restores the default zerostate before each fresh network (the D1 election run had modified p15). The scripts read signing keys only on the server and do not print them.

```bash
R=runs/d2
H=bin/remote-sh.sh
slug=d1-base                       # or i2, as mapped below
run=d2-base-s1-d256-a1             # replace with the exact run name below
"$H" "export D2_SLUG=$slug D2_RUN=$run D2_RESET_ZERO=1; $(cat "$R/prepare-network.sh")"
"$H" "export D2_SLUG=$slug D2_RUN=$run; $(cat "$R/wait-ready.sh")"
# After sending the scenario input:
"$H" "export D2_SLUG=$slug D2_RUN=$run D2_LABEL=post-input D2_INTERVAL=15 D2_SAMPLES=21; $(cat "$R/monitor-network.sh")"
"$H" "export D2_RUN=$run; $(cat "$R/stop-network.sh")"
"$H" "export D2_SLUG=$slug D2_RUN=$run; $(cat "$R/restart-network.sh")"
"$H" "export D2_SLUG=$slug D2_RUN=$run D2_LABEL=post-restart D2_INTERVAL=15 D2_SAMPLES=9; $(cat "$R/monitor-network.sh")"
"$H" "export D2_RUN=$run; $(cat "$R/stop-network.sh")"
```

The executed run names were:

| Input | Baseline run | Audited run | Server input |
| --- | --- | --- | --- |
| S1 depth 30 bounded | `d2-base-s1-d30-a1` (one RPC), then `d2-base-s1-d30-all-a1` (four RPCs) | `d2-i2-s1-a1` | `<server-workdir>/scratch/d2-input-gen/s1-depth30.json` |
| S1 depth 256 full | `d2-base-s1-d256-a1` | `d2-i2-s1-a1` | `<server-workdir>/scratch/d2-input-gen/s1-depth256.json` |
| S2 shard source | `d2-base-s2-shard-a1` | `d2-i2-s2-shard-a1` | `<server-workdir>/scratch/d2-input-gen/s2-shard.json` |
| S2 MC source | `d2-base-s2-mc-a1` | `d2-i2-s2-mc-a1` | `<server-workdir>/scratch/d2-input-gen/s2-mc.json` |
| S3 | `d2-base-s3-a1` | `d2-i2-s3-a1` | `<server-workdir>/scratch/d2-input-gen/s3.json`, fields `init_message` then `body_message` |
| S4 | `d2-base-s4-a1` | `d2-i2-s4-a1` | p3 and p5 JSON files under each server run; D2 copies at `s4-p3-collector.json`, `s4-p5-half-burn.json`, `s4-p5-full-burn.json` |
| S5 | `d2-base-s5-a1` | `d2-i2-s5-a1` | `p28-zero.json`, `p36-duplicate.json`, `p36-valid.json`, `p36-subset2.json`, `p14-valid.json` under the server run as applicable |

For S1/S2, set `input` to the JSON basename in the table (`s1-depth30`, `s1-depth256`, `s2-shard`, or `s2-mc`) and `label` to the same value. Set `address` and `message_hash` from input-summary.json (`runs/d2/input-summary.json`, working archive, not published) and s1-depth30-input-summary.json (`runs/d2/s1-depth30-input-summary.json`, working archive, not published). The exact funding/broadcast/confirmation invocations were:

```bash
"$H" "export D2_SLUG=$slug D2_RUN=$run D2_ADDR=$address D2_AMOUNT=10 D2_LABEL=$label; $(cat "$R/fund-account.sh")"
"$H" "export D2_RUN=$run D2_INPUT=<server-workdir>/scratch/d2-input-gen/$input.json D2_FIELD=message D2_LABEL=$label; $(cat "$R/send-external-all.sh")"
"$H" "export D2_MESSAGE_HASH=$message_hash; $(cat "$R/confirm-message.sh")"
"$H" "export D2_MESSAGE_HASH=$message_hash; $(cat "$R/decode-transaction.sh")"  # S2 audited
```

S3 used the same funding command with `D2_ADDR=-1:2fe9ce71816d3338f8946da80d6ff68c3da7f7fb77a52b527c6b9a37ff59382e`, then:

```bash
"$H" "export D2_RUN=$run D2_INPUT=<server-workdir>/scratch/d2-input-gen/s3.json D2_FIELD=init_message D2_LABEL=s3-init; $(cat "$R/send-external-all.sh")"
"$H" "export D2_MESSAGE_HASH=8d2074cf4e1716f2c8e00252cfba1c43e16e52765128cee536dbcc8385e26380; $(cat "$R/decode-transaction.sh")"
"$H" "export D2_RUN=$run D2_INPUT=<server-workdir>/scratch/d2-input-gen/s3.json D2_FIELD=body_message D2_LABEL=s3-body; $(cat "$R/send-external-all.sh")"
"$H" "export D2_SLUG=$slug D2_RUN=$run D2_LABEL=s3-next-archive D2_INTERVAL=15 D2_SAMPLES=31; $(cat "$R/monitor-network.sh")"  # baseline extension to MC 201
"$H" "export D2_SLUG=i2 D2_RUN=d2-i2-s3-a1; $(cat "$R/start-joiner.sh")"
"$H" 'timeout 8 "<server-workdir>/target/i2/release/tycho" node list-archives --control-socket "<server-workdir>/net/d2-i2-s3-a1/control1.sock"'
```

The archive interval is fixed at `Archive::MAX_MC_BLOCKS_PER_ARCHIVE = 100` in `block-util/src/archive/mod.rs:33`; the node config has `store_archives=true` but no interval setting to shorten. Node 5 used a new key, loopback ports 20005/8005/10005, and an empty `db5`. The joiner's RPC query used `D2_RPC=http://127.0.0.1:8005/rpc` with `confirm-message.sh`.

For S4, the exact config and transfer command shape was:

```bash
"$H" "export D2_SLUG=$slug D2_RUN=$run D2_PARAM=3 D2_VALUE_FILE=<server-workdir>/net/$run/p3.json D2_LABEL=s4-p3; $(cat "$R/send-config-file.sh")"
"$H" "export D2_SLUG=$slug D2_RUN=$run D2_PARAM=5 D2_VALUE_FILE=<server-workdir>/net/$run/p5-full.json D2_LABEL=s4-p5-full; $(cat "$R/send-config-file.sh")"
"$H" '"<server-workdir>/target/i2/release/tycho" tool bc get-param --rpc http://127.0.0.1:8001/rpc 5' # audited run; use d1-base for baseline
"$H" "export D2_SLUG=$slug D2_RUN=$run D2_ADDR=0:3333333333333333333333333333333333333333333333333333333333333333 D2_AMOUNT=10 D2_LABEL=s4-full-base-transfer; $(cat "$R/fund-account.sh")"
python3 "$R/check-s4-flow.py" "$R/i2-s4-two-block-flow.json" 1000000000
```

The baseline first used `p5.json` (1/2) with destination `0:2222…2222`, then `p5-full.json` (1/1) with destination `0:3333…3333`. The audited run used p5 1/1 and the latter destination. `fund-account.sh` has a 90-second cap: on the halted baseline it timed out while tracing the transfer, because all RPC servers had exited; the independent shard block and MC error logs establish delivery. On audited it returned both source and destination transaction hashes and destination balance 10. `extract-value-flow.py` took `node1.stdout.log` and MC range 28–29; i2-s4-equations.json (`runs/d2/i2-s4-equations.json`, working archive, not published) is the checked arithmetic.

For S5, the invocation below was repeated with the parameter, file, and label in each table row:

```bash
"$H" "export D2_SLUG=i2 D2_RUN=d2-i2-s5-a1 D2_PARAM=28 D2_VALUE_FILE=<server-workdir>/net/d2-i2-s5-a1/p28-zero.json D2_LABEL=p28-zero; $(cat "$R/send-config-file.sh")"
```

The script calls `tycho tool bc set-param --rpc http://127.0.0.1:8001/rpc --key <server-read master key> <param> <JSON>`. The baseline used only the first row, with `D2_SLUG=d1-base`, `D2_RUN=d2-base-s5-a1`, and that run's JSON path.

| Order | Param | Server JSON | Label | Effective/rejection evidence |
| --- | ---: | --- | --- | --- |
| 1 | 28 | `p28-zero.json` | `p28-zero` | Rejected by all four at MC 10; baseline panic at MC 15 |
| 2 | 28 | `p28-before.json` | `p28-restore` | Original valid value restored |
| 3 | 36 | `p36-duplicate.json` | `p36-duplicate` | Rejected by all four at MC 170 |
| 4 | 36 | `p36-valid.json` | `p36-valid` | Four-member set effective at key block 274 |
| 5 | 36 | `p36-subset2.json` | `p36-subset2` | Rejected by all four at MC 279; rejection repeated after restart |
| 6 | 36 | `p36-valid.json` | `p36-restore` | Valid set retained |
| 7 | 14 | `p14-valid.json` | `p14-valid` | Reward +1 effective at key block 428 |

## Evidence paths

Local small evidence is under `v2/runs/d2/` (`runs/d2`, working archive, not published); full logs and databases are on the server at `<server-workdir>/net/<run>/node[1-5].stdout.log` and `db[1-5]`. The generator source is input-gen (`runs/d2/input-gen/src/main.rs`, working archive, not published); its generated BOC JSON files remain only at `<server-workdir>/scratch/d2-input-gen/`.

- **S1:** `base-s1-d30-all-{samples,restart-samples,block-times,block-id-comparison}.*`, `base-s1-d256-{samples,restart-samples,last-collated}.*`, `i2-s1-d30-samples.tsv`, `i2-s1-d256-samples.tsv`, `i2-s1-restart-samples.tsv`, `i2-s1-block-id-comparison.json`, and the two audited `confirmed.json` files. Calibration/first trial files retain the depth 27 and one-RPC depth 30 observations.
- **S2:** `base-s2-{shard,mc}-failure-excerpt.log`, their restart excerpts and samples, `i2-s2-{shard,mc}-{samples,restart-samples,transaction,confirmed,block-id-comparison}.*`.
- **S3:** `base-s3-{init,body}-transaction.json`, `base-s3-body-samples.tsv`, `base-s3-next-archive-samples.tsv`, `base-s3-archive-{switch101,failure-excerpt}.log`, restart failure/samples; `i2-s3-{body-samples,restart-samples,archives-after101,joiner-archive-download,joiner-status,joiner-body-confirmed,block-id-comparison}.*`.
- **S4:** `base-s4-{initial-flow,pre-halt-flow,shard9-flow,full-failure-excerpt,full-restart-failure-excerpt,half-burn-samples,full-samples,full-restart-samples}.*`; `i2-s4-{p3-effective,p5-effective,shard-transfer-flow,two-block-flow,equations,full-samples,full-restart-samples,block-id-comparison}.*`. The source-run log `s4-full-base-transfer-fund.log` contains the baseline RPC connection failures after the halt; it was not copied into Git.
- **S5:** `base-s5-p28-zero-panic.log`, baseline samples and restart result; `i2-s5-p28-zero-rejections.log`, p28 timing and samples; p36 candidate inputs, rejection results, samples, effective valid set; p14 effective config/value flow; `i2-s5-block-id-comparison.json`.

The D2 scripts and small evidence were committed only under `v2/runs/d2/`; this handoff is outside that commit boundary.

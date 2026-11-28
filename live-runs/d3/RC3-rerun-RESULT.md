# RC3 shortened live rerun (task `tasks/D4-rc3-rerun.md`)

Binary: `<server-workdir>/target/rc3/release/tycho` on the test server, SHA-256
`12fe232e3a5074f50b44e6243bef4d2ec81b5704dbfa6e14f37a1d742473cbf3` (equal to the
value in the task and in `RELEASE-rc3.md`; recorded again in every run's
`binary-sha256.txt`). Source check before the first run: the local worktree
`work/rc3/tycho` is at `c406f588cedec231160851b19b81a5df750cacc1`
(`git describe --exact-match` = `audited/v1.0.0-rc3`, clean); the SHA-256 of all
829 tracked files of that tree, hashed file by file, is identical on the server
copy `<server-workdir>/src/rc3/tycho` (aggregate `5490447c678f…` on both sides).
No rebuild was needed. (That one file-hash comparison was run with a direct
read-only call to the test server because the file list was passed on the command
line; every other server command went through `bin/remote-sh.sh`.)

Harness: `prepare-network.sh` (new `rc3` slug: same legacy-wallet and
no-minter adjustments as rc2, rc3 binary and source), new scripts
`rc3-lib.sh`, `rc3-normal-run.sh`, `rc3-ban-run.sh`, `rc3-cli-run.sh`,
`rc3-gov-run.sh`, `rc3-transfers.py`, all staged as `<server-workdir>/net/d3-f/`;
`d3b-config-view.py`, `compare-blocks.sh`, `stop-network.sh` and
`wait-ready.sh` unchanged. Process probe by command line
(`--keys <run>/keys<i>.json`), never by parent pid. Elections: 420 s elected
period, idempotent `elect once` every 15 s and `elect recover` every 60 s per
validator. Loopback only, cores 0–15, one network at a time; after each part
the network was stopped, `pgrep -c -x tycho` was 0, the node databases were
deleted and the logs kept under `<server-workdir>/net/<run>/`.

## Part 1 — normal path: **PASS**

Run `rc3-p1-normal-a1` (fresh election network, `global_id` −20261128).
Evidence: `RC3-evidence/rc3-p1-normal-a1/`.

| UTC (2026-11-28) | MC | Event |
| --- | ---: | --- |
| 10:32:58 | 3 | four validators ready, same MC3 block id; `check-config`: `equals_active: true`, `admission: accepted`, rc 0 |
| 10:32:58 | 3 | elector `-1:3333…3333` code root `61a7c5e413a5f2d721b2aba7c25b348ac6540d16ad85bbbe30a0ac3aba8d887f` = FX5 handoff value = root of the embedded `cli/res/elector_code.boc` |
| 10:34:52 | 35 | rotation 1 at key block 35: `eef9e2a5b3f3…` (genesis) → `ac87992c5814…` |
| 10:34:57 | 35 | master-key `set-param 14` (`masterchain_block_fee` 1,700,000,000 → …001), preflight passed, sent |
| 10:35:03 | 38 | p14 = …001 **active** at key block 38; config contract seqno 0 → 1 |
| 10:35:08–10:36:53 | — | two fresh masterchain EverWallets funded with 50 each from the giver, then 20 transfers of 1 token alternating A→B / B→A: 20 sent, 20 delivered (source and destination transaction hashes in `transfers.tsv`) |
| 10:36:53 | — | final balances identical on all four nodes: A 48,985,350,742, B 48,995,351,068 nanotokens (`wallet-balances-per-node.tsv`) |
| 10:41:53 | 154 | rotation 2 at key block 154: → `f869a91ccae1…`; elector `active_id` 1795862508, past elections 1795862088 and 1795862508 |
| 10:42:19 | — | stop; final `check-config` accepted and equal; p14 still …001 |

Stored block ids: 168 common keys (159 masterchain, 9 shard) on all four, 0
mismatches (`compare-final.json`). No `rejecting config contract update`, no
`panicked at`, no `Error:` line in any node log.

Limit: the elector code root was read from the live elector account at MC3
(no code change was sent in this run), not by decoding `zerostate.boc`.

## Part 2 — paused validator with default settings: **PASS**

Run `rc3-p2-ban-a1` (fresh four-validator network, default mode, no
elections, `global_id` −20261129). Evidence: `RC3-evidence/rc3-p2-ban-a1/`,
`RC3-evidence/rc3-config-probe/`.

Configuration: `prepare-network.sh` ran without `D3_CONFIG_JQ`; the node
configs are what `tycho init config` (via `just init_node_config`) and
`gen-network.sh` produce. **The generated file does not list the ban table**:
`.mempool` is absent from the generated `config.json` and from all four node
configs (`generated-config-mempool.json`, `config<i>-mempool.json` = `null`),
so the nodes use the binary's built-in default. For the value itself,
`tycho init config --all` with the same binary writes the full table with
`"query_limit_reached": {"duration": "2m", "toleration": null}` (other tags:
`bad_query` 5m, `forked_point` 30m with toleration 1 day × 3, the rest 1 day;
`config-all-mempool.json`). A file written by an older binary with `--all`
would list 24 h and keep it.

Pauses (all recorded; the harness stops at the first pause that produces
`query limit reached`):

| # | Node | `SIGSTOP` → `SIGCONT` (UTC) | `query limit reached` lines | Bans |
| ---: | ---: | --- | ---: | --- |
| 1 | 1 | 10:43:27.357 → 10:43:37.360 | 2 (node 1 against nodes 2 and 4, `tag=Broadcast`, 10:43:37.360 / .542) | node 1 bans node 2 and node 4 |

Journal of node 1 (`journal-node1.json`; nodes 2–4 have only `NodeStarted`):

| UTC | Peer | Entry |
| --- | --- | --- |
| 10:43:37.360 | node 2 (`4d2c2332`) | `Event(QueryLimitReached)`, `Banned … ban until 10:45:37.360Z` |
| 10:43:37.542 | node 4 (`0e07376b`) | `Event(QueryLimitReached)`, `Banned … ban until 10:45:37.542Z` |
| 10:45:37.361 | node 2 | `Unbanned — ban removed` |
| 10:45:37.543 | node 4 | `Unbanned — ban removed` |

Ban length: 2 min 0.001 s for both peers. Node 1's own points (from its log):
first own point after `SIGCONT` at 10:43:37.555; **during the ban it produced
a point only in every second round** (200 points for rounds 142…540, steady
0.6 s spacing, e.g. rounds 220, 222, 224…); first own point after the removal
at **10:45:37.376 (15 ms after `Unbanned`)**, then full rate (411 points in
the next 124 s, at most 0.30 s apart). Node 1's last anchor stayed within one
sample of its engine round throughout (`samples.tsv`), and its MC height
followed the peers (11 → 75). No operator action. After the run: no bans on
any node, stored block ids 79 common keys, 0 mismatches; no `panicked at` or
`Error:` lines.

Compared with rc2 (`D3b-F-step12-13-RESULT.md`): with the 2-minute ban rc2
node 1 had banned all three peers and produced no own point until the expiry;
here it banned two and kept producing at half rate. Either way the default
now ends the loss after 2 minutes instead of 24 hours.

## Part 3 — CLI checks on a live network: **PASS**

Run `rc3-p3-cli-a1` (fresh four-validator network with the election-mode
zerostate, 420 s period, no election clients, `global_id` −20261130); all
commands against node 1's RPC with the master key on stdin. Evidence:
`RC3-evidence/rc3-p3-cli-a1/` (`steps.tsv`, one `.out`/`.err` per step,
`config-seqno.txt`). Neither `--skip-admission-check` nor
`--allow-validator-set` was sent with any `set-param`; the override was used
only for the proposal payload and for one vote payload that was printed and
not sent.

| UTC | Step | rc | Output (stderr) |
| --- | --- | ---: | --- |
| 10:48:52 | `tool bc check-config` (normal state) | 0 | `{"equals_active":true,"differences":[],"admission":"accepted","reason":null}` |
| 10:48:52 | `set-param --raw-value 1 te6ccgEBAQEAAgAAAA==` (empty cell) | 1 | `Error: config param 1 refused by node admission: config param 1: cell underflow` |
| 10:49:07 | `set-param 34 <current p34>` | 1 | `Error: config param 34: direct writes to validator set parameters 32 through 37 require --allow-validator-set; in v1.0.0 a set change while the previous switch is pending permanently stops every validator` |
| 10:49:07 | `set-param 35 <same set>` | 1 | same message for `config param 35` |
| 10:49:22 | `gen-proposal set-param --raw-value 1 <empty cell>` | 1 | `Error: config param 1 refused by node admission: config param 1: cell underflow` |
| 10:49:22 | same with `--skip-admission-check` | 0 | `warning: skipping node configuration admission check for param 1`; proposal `e7e1c083…8958`, critical, price 1.00291456 |
| 10:49:27 | proposal sent from the giver with 3 tokens | — | delivered (destination tx `436b1238…`); `list-proposals` shows it (`SetParam`, param 1, value `te6ccgEBAQEAAgAAAA==`, 0 voters) |
| 10:49:37 | `gen-proposal-vote <hash>` (validator 1 key) | 1 | `Error: config param 1 refused by node admission: config param 1: cell underflow` |
| 10:49:37 | same with `--skip-admission-check` (control, payload **not sent**) | 0 | warning line; payload printed — so the refusal above is the admission check, not a key or proposal problem |
| 10:49:37 | `check-config` again | 0 | equal, accepted |

Config contract seqno (account data after the dictionary reference): 0
before, 0 after the refused p1, 0 after the refused p34/p35, 0 at the end. No
`rejecting config contract update` on any node; 22 common stored keys, 0
mismatches.

## Part 4 — stored-but-rejected value, late repair: **PASS**

Run `rc3-p4-gov-a1` (fresh election network, 420 s period, `global_id`
−20261131), harness `rc3-gov-run.sh`: the `d3b-g-rc2-late-a1` sequence with
the rc3 CLI (override only where the sequence needs a value that nodes
reject) and repair at S1 `unfreeze_at` + 2 periods. Evidence:
`RC3-evidence/rc3-p4-gov-a1/` (`events.tsv`, `timeline.tsv` every 10 s,
`timeline.jsonl` with full hashes and elector state, `elector-*.json`,
`check-config-*.json`, `send-*.err`, `rejections-node<i>.log`). Columns as
in `D3b-B-step7-RESULT.md`: **active** = node config over RPC
(`getBlockchainConfig`), **stored** = config contract dictionary, hashes
are the first 12 hex digits of the parameter cell hash.

Sets: G = `a98bd23e03d2` (genesis), S0 = `5d0241a7a15b` (elect_at
1795863131 = 10:52:11), S1 = `c281d2e97769` (`utime_since` 1795863551 =
10:59:11, `unfreeze_at` 1795864031 = 11:07:11), S1′ = `2a6f1a21aeab`
(1795864160 = 11:09:20), S1″ = `56459d375762` (1795864769 = 11:19:29,
`utime_until` 11:26:29), S3 = `9c8c0808be1a`, S4 = `bd6d3b882b1f`,
S5 = `3f8ff91aaa5f`.

| UTC (2026-11-28) | MC | Event | Node active 34 | Contract stored 34 | Elector state |
| --- | ---: | --- | --- | --- | --- |
| 10:50:21 | 3 | genesis set; elector code root `61a7c5e4…887f` | G | G | election 1795863131 open |
| 10:52:24 | 37 | rotation 1 (key block 35); p14 = …001 **active** at key block 37 (no override, preflight passed) | S0 | S0 | active_id 1795863131 |
| 10:52:23 | 38–39 | malformed p1 sent **with `--skip-admission-check`** (stderr: `warning: skipping node configuration admission check for param 1`); all four `rejecting config contract update: config param 1: cell underflow` at MC38 and MC39 | S0 | S0 | stored p1 `96a296d224f2` vs active `9ceb31355c2c` |
| 10:52:25 | — | `check-config` → **rc 1**, `"admission":"rejected"`, `"reason":"config param 1: cell underflow"` | S0 | S0 | — |
| 10:52:25 | — | p14 = …002 **without override refused by the CLI**: `Error: config param 14 refused: stored configuration is already rejected by nodes (config param 1: cell underflow); candidate remains rejected (config param 1: cell underflow)`; resent with the override | S0 | S0 | — |
| 10:53:10 | 50 | p14 = …002 stored (`1729b9d6e79c`), **not active** (active stays …001, key block still 37) | S0 | S0 | — |
| 10:58:55 | 148 | S1 elected, stored p36 = S1; rejected at MC148 | S0 | S0 (36: S1) | finished=true, 4 members, 120,000 |
| 10:59:14 | 153 | contract rotates stored 36 → 34 at S1 `utime_since`; rejected at MC153 | **S0** | **S1** | finished=true |
| 11:07:21 | 291 | **S1 `unfreeze_at` passed: S1 past entry deleted, credits 4, and the finished election is cleared; new election 1795864160 announced at once** (still before the repair) | S0 | S1 | current_election 1795864160 open, 0 → 4 members |
| 11:09:24 | 319, 325 | election 1795864160 finished, S1′ stored (p36 at MC319, p34 at MC325), both rejected | S0 | S1′ | finished=true |
| 11:17:35 | 464 | S1′ unfreeze: cleared again, election 1795864769 announced; stakes of S1 and S1′ returned and re-staked by the clients (wallets 39,999 ↔ 9,999) | S0 | S1′ | open → 4 members |
| 11:19:37 | 491, 497 | election 1795864769 finished, S1″ stored; rejected | S0 | S1″ | finished=true |
| 11:21:16 | 526 | before repair: `check-config` rc 1; **repair: master key `set-param --raw-value 1 <original>` without override, preflight passed, rc 0** | S0 | S1″ | active_id 1795863131 (S0) |
| 11:21:19 | 527 | **key block 527**: config admitted; active p1 original, active p14 = …002 (the stuck value), active 34 = S1″ (inside its term); `check-config` rc 0, equal | **S1″** | S1″ | active_id **1795864769** (S1″); S0 `unfreeze_at` moved to 1795864940 |
| 11:22:30–11:23:11 | 547–558 | S0 stakes released (credits 4) and recovered: wallets 39,999 → **70,218** each | S1″ | S1″ | past elections: S1″ only |
| 11:24:32 | 582 | next normal election 1795865189 announced, 4 members, 120,000 | S1″ | S1″ | open |
| 11:26:35 | 616 | **rotation to S3** at key block 616 | **S3** | S3 | active_id 1795865189 |
| 11:28:37 | 651 | S1″ stakes recovered (wallets 40,217 → 70,259) | S3 | S3 | — |

All four nodes logged the same eight rejections (MC38, 39, 148, 153, 319,
325, 491, 497), all `config param 1: cell underflow`, none after the repair.
Blocks never stopped. At the end of part 4 (11:21:54): 568 common stored
keys on all four, 0 mismatches (`compare-part4.json`).

Against the expectation: the finished election was cleared, a new election
was announced, the next set was elected and became active, and stakes were
recovered — **all observed**. In rc2 (`d3b-g-rc2-late-a1`) the same sequence
left `active_id = 0` and no election for 35 minutes. One difference from the
wording of the task: the clearing does not wait for the repair. It happens at
the first tick after the finished election's stake record is released (S1
`unfreeze_at`, 14 minutes before the repair), so while the config stays
rejected the elector holds one election per period, returns each set's stake
at its `unfreeze_at` although the set never validated, and the old set S0
keeps validating with its stake still frozen. The repair then activates the
most recently elected set, which here was still inside its term.

## Part 5 — soak: **PASS**

Same network, from 11:21:54 to 11:41:54 (20 minutes, `soak-heights.tsv`,
`soak-transfers.tsv`). Two fresh masterchain wallets funded from the giver,
then 2 transfers every ~25 s: **80 transfers + 2 fundings, all delivered**
(rc 0, source and destination hashes recorded). Three more normal rotations
during the soak: S3 (key block 616), S4 `bd6d3b882b1f` (key block 734,
11:33:33), S5 `3f8ff91aaa5f` (key block 853, 11:40:32), each followed by
stake recovery (wallets back to 70,259 / 70,313).

- Node processes: the same four pids at start and end (`pids-at-start.txt`,
  `pids-at-end.txt`, `alive-before-stop.txt`); no node exit.
- MC 537 → 876 on all four; RSS 154,572–156,320 KiB at the start, 161,644–
  167,884 KiB at the end.
- Validators by their own points: 3,987 own points each in the 20 minutes,
  last own point of all four at round 10313 at 11:41:54.766; ban journals
  contain only `NodeStarted` on every node; no bans at the end.
- `panicked at` / `Error:`: none in any node log (stdout and file logs).
- Final stored block ids: **927 common keys (876 masterchain, 51 shard), 0
  mismatches** (`compare-final.json`); final `check-config` equal, accepted.

## Server state at the end

After part 5 the network was stopped (`stop.log`: no remaining tycho
process), the four node databases of every run were deleted, logs kept
under `<server-workdir>/net/rc3-p{1,2,3,4}-*/`. Checked at 11:43 UTC:
`pgrep -c -x tycho` = **0**.
Nothing outside `<server-workdir>` was written; nothing under `/tmp`.

## Summary

| Part | Verdict | Deciding observation |
| --- | --- | --- |
| 1 Normal path | PASS | two rotations (key blocks 35, 154), p14 active at key block 38, 20/20 transfers, 168 common keys 0 mismatches, elector root `61a7c5e4…887f` |
| 2 Default ban | PASS | generated config has no ban table; first pause → `Banned … until 10:45:37.360Z`, `Unbanned` 10:45:37.361, own point 10:45:37.376 |
| 3 CLI checks | PASS | p1/p34/p35 `set-param` and `gen-proposal` refused, vote for the override proposal refused; config seqno 0 → 0 |
| 4 Late repair | PASS | stale election cleared at S1 unfreeze; repair without override → key block 527, active_id = S1″; S0 stakes recovered; S3 active at key block 616 |
| 5 Soak | PASS | 20 min, 80/80 transfers, same pids, no panic, 927 common keys 0 mismatches |

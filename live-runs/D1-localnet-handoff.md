# D1 localnet handoff

**Status: all six steps done.** The shared server was left with no `tycho` processes. No product code was changed, no hostile input was sent, and nothing was pushed. All server activity used `v2/bin/remote-sh.sh` or `v2/bin/remote-cargo.sh`, cores 0–15, paths under `<server-workdir>`, and loopback listeners.

Source identities: upstream baseline Tycho `0212f7255ea9633c8bc9451fe3cf8c1af554e880` (copy at `v2/work/d1-base/tycho`, slug `d1-base`); audited integrated `v2/work/i1` Tycho `18b019e9c983db9b37b90e01378888eb178c5a2c` with sibling checkouts (slug `d1-i1`). Both release builds exited 0. The actual binaries are `<server-workdir>/target/<slug>/release/tycho` on the server.

## Step results

| Step | Outcome and observed numbers | Evidence |
| --- | --- | --- |
| 1. Baseline bring-up | **Done.** Upstream `just init_zerostate_config`, `just init_node_config`, `scripts/gen-network.sh --dir "$run" 4`, and `scripts/run-node.sh` on four nodes. All four agreed over 181 seconds: MC 26 → 43 → 60 → 77; base shard 1 → 2 → 3 → 4. Every status and block-list query exited 0. Zerostate root/file hashes `4d2c67c4…` / `56de52f8…`. | Local `v2/runs/d1/d1-base-a1/{RESULT.md,status-samples.tsv}`; server `<server-workdir>/net/d1-base-a1/{RESULT.md,status-samples.tsv,node[1-4].stdout.log}`. |
| 2. Audited bring-up | **Done.** Same upstream procedure, same four-validator count, default zerostate config; `gen-network.sh` exited 0. Audited root/file hashes `62d3db11…` / `faaed2ca…`. All four agreed over 180 seconds: MC 7 → 23 → 40 → 57; base shard 0 → 1 → 2 → 3; all queries exited 0. `ss` showed UDP node, TCP RPC, and TCP metrics ports bound only to `127.0.0.1`. | Local `v2/runs/d1/d1-i1-a1/{RESULT.md,status-samples.tsv,listeners.txt}`; server same run directory with full node logs. |
| 3. Restart | **Done on audited default network.** SIGTERM on validator 4 for 60 seconds: nodes 1–3 advanced MC 64 → 79; node 4 caught up to all at MC 87 within 30 seconds of restart, then MC 96 at 60 seconds. SIGKILL for 60 seconds: nodes 1–3 advanced MC 101 → 115; node 4 caught up to all at MC 123 within 30 seconds, then MC 132 at 60 seconds. | Local `v2/runs/d1/d1-i1-a1/restart-{clean,kill9}.tsv`; server same paths plus `node4.stdout.log`. |
| 4. Transfers | **Done on audited default network.** Upstream `giver.py` funded a fresh MC wallet address with 10 tokens and a base-workchain address with 5. The new MC wallet activated and sent 1 token to another MC address, then 1 to the base address using `v2/runs/d1/wallet-transfer.py`. All four nodes returned identical final balances with exit 0: giver `999999984822858260`, active MC wallet `7793916517`, MC recipient `1000000000`, base recipient `5999999997` nanotokens. Transaction hashes are in the logs. | Local `v2/runs/d1/d1-i1-a1/{transfer-*-giver.log,wallet-*-transfer*.log,transfer-final-balances.tsv}`; server same paths. |
| 5. Elections | **Done on both builds.** Param 15: elected-for 180 s, election start-before 120 s, end-before 20 s, stake-held 60 s. Param 16 min validators 4; param 17 default. Each validator submitted 30,000 tokens through repository `elect` tooling. Baseline rotations: key blocks **35** and **125**. Audited rotations: key blocks **35** and **86**. All four nodes advanced after both rotations. Full old/new representation hashes below. | Local `v2/runs/d1/d1-{base,i1}-election-a1/{RESULT.md,rotation-samples.tsv,elect*.stdout.log,elect-once*.log}`; server same run directories with full node logs. |
| 6. Fresh joiner | **Done on audited election network after rotation 1.** Node 5 was created from a new key and empty database, was not in `zerostate.validators`, and had no election client. It matched the four validators at MC/shard 52/3, 69/4, 86/5, then **100/6 after rotation 2**. Every query exited 0, `is_synced=true`, `in_current_vset=false`. | Local `v2/runs/d1/d1-i1-election-a1/{joiner-samples.tsv,node5-excerpt.log,RESULT.md}`; server same run directory with full `node5.stdout.log`. |

The vset hashes are the cell representation hashes of on-chain config parameter 34, computed by `nekoton.Cell.decode(param).repr_hash.hex()` from `tycho tool bc get-param --raw-value`. The key block seqno comes from that CLI response's `seqno` field; the elector `active_hash` matched the new hash in both audited rotations and the second baseline rotation.

| Source | Rotation | Key block | Old hash | New hash |
| --- | ---: | ---: | --- | --- |
| Baseline | 1 | 35 | `816956e62f1bac99f6023a3771f3e825c05f35616834748d56245b16a4e19ec1` | `4faca2ff47f99841a4884e96b546d1af21a314ea50c756067308a1ddd482d0fe` |
| Baseline | 2 | 125 | `4faca2ff47f99841a4884e96b546d1af21a314ea50c756067308a1ddd482d0fe` | `cc7ef882218115899446e96e9c506fe2372b88524a5bd9f1a3a9f8c29d01d43f` |
| Audited | 1 | 35 | `8a2dab980ad1998294585fb3ea04e0e9887d2bfb3b11bd199569d6681b418119` | `0a359e4b433072a985e39a71c51ec3e8e65f44977bbe89720b3505c7210b84c0` |
| Audited | 2 | 86 | `0a359e4b433072a985e39a71c51ec3e8e65f44977bbe89720b3505c7210b84c0` | `a8239aa3d82c9a967c04d0a0a07175e05040d83467a6162fc1032e320eed53ef` |

## Reproduce the network

Use a fresh run name. These are the exact upstream build and generation commands used, with only the slug and run name varied. Run the first block **locally** from the audit checkout. Build before remote initialization: `remote-cargo.sh` rsyncs source and may delete generated config files in its slug.

```bash
ROOT=<audit-archive>
# For baseline only; leave the audited work/i1 source as supplied.
rsync -a --exclude .git --exclude target --exclude .temp "$ROOT/ref/tycho-base/" "$ROOT/work/d1-base/tycho/"
slug=d1-i1                                      # or d1-base
workspace="$ROOT/work/i1"                      # or "$ROOT/work/d1-base"
"$ROOT/bin/remote-cargo.sh" "$workspace" "$slug" tycho 'TYCHO_BUILD_PROFILE=release just build'
```

Save each server-side block below as a local temporary `.sh` file, then run `"$ROOT/bin/remote-sh.sh" "$(cat /tmp/d1-block.sh)"` after substituting that block's filename. The wrapper does not forward stdin. Set `slug`, `run_name`, and `mode` at the top of the preparation block. `mode=default` reproduces steps 1–4, and `mode=election` reproduces steps 5–6. All four nodes' generated configs must be patched before any node starts because upstream `gen-network.sh` writes `0.0.0.0` RPC and metrics listeners and its node template defaults `local_ip` to `0.0.0.0`.

```bash
set -euo pipefail
slug=d1-i1
run_name=d1-i1-election-a2
mode=election
src="<server-workdir>/src/$slug/tycho"
bin="<server-workdir>/target/$slug/release/tycho"
run="<server-workdir>/net/$run_name"
test -x "$bin" && test ! -e "$run"
mkdir -p "<server-workdir>/net"
cd "$src"
export TYCHO_BIN_PATH="$bin" TYCHO_BUILD_PROFILE=release
test -e zerostate.json || just init_zerostate_config
test -e config.json || just init_node_config
if [ "$mode" = election ]; then
  jq '.params["15"] = {"validators_elected_for":180,"elections_start_before":120,"elections_end_before":20,"stake_held_for":60} | .params["16"].min_validators = 4' zerostate.json > zerostate.json.tmp
  mv zerostate.json.tmp zerostate.json
fi
./scripts/gen-network.sh --dir "$run" 4
for i in 1 2 3 4; do
  jq '.local_ip = "127.0.0.1" | .public_ip = "127.0.0.1" | .rpc.listen_addr = ("127.0.0.1:" + (.rpc.listen_addr | split(":")[1])) | .metrics.listen_addr = ("127.0.0.1:" + (.metrics.listen_addr | split(":")[1]))' "$run/config$i.json" > "$run/config$i.json.tmp"
  mv "$run/config$i.json.tmp" "$run/config$i.json"
done
for i in 1 2 3 4; do
  nohup env TYCHO_BIN_PATH="$bin" TYCHO_BUILD_PROFILE=release bash ./scripts/run-node.sh --dir "$run" "$i" > "$run/node$i.stdout.log" 2>&1 < /dev/null &
  echo $! > "$run/node$i.pid"
done
```

For elections, run this on the server through `remote-sh.sh` after the nodes have started. `scripts/elect-node.sh` uses 30-second start and end offsets. Query `tycho elect get-state` to find the next open election. For the second cycle, submit one stake per validator through `tycho elect once` during that open election; this was necessary for the 180-second timing on both builds.

```bash
slug=d1-i1
run_name=d1-i1-election-a2
src="<server-workdir>/src/$slug/tycho"
bin="<server-workdir>/target/$slug/release/tycho"
run="<server-workdir>/net/$run_name"
cd "$src"
for i in 1 2 3 4; do
  nohup env TYCHO_BIN_PATH="$bin" TYCHO_BUILD_PROFILE=release bash ./scripts/elect-node.sh --dir "$run" "$i" > "$run/elect$i.stdout.log" 2>&1 < /dev/null &
  echo $! > "$run/elect$i.pid"
done
# Once the next current_election is open after rotation 1:
"$bin" elect get-state --control-socket "$run/control1.sock" | jq '{active_id,current_election}'
for i in 1 2 3 4; do
  "$bin" elect once --node-keys "$run/keys$i.json" --config "$run/elections$i.json" --control-socket "$run/control$i.sock" > "$run/elect-once$i.log" 2>&1
done
```

For the fifth node, execute the following only **after** rotation 1. Do not start an election client for node 5. Its separate database must not already exist.

```bash
slug=d1-i1
run_name=d1-i1-election-a2
src="<server-workdir>/src/$slug/tycho"
bin="<server-workdir>/target/$slug/release/tycho"
run="<server-workdir>/net/$run_name"
test ! -e "$run/db5"
cd "$src"
umask 077
"$bin" tool gen-key > "$run/keys5.json"
jq --arg db "$run/db5" --arg socket "$run/control5.sock" '.port = 20005 | .local_ip = "127.0.0.1" | .public_ip = "127.0.0.1" | .storage.root_dir = $db | .rpc.listen_addr = "127.0.0.1:8005" | .metrics.listen_addr = "127.0.0.1:10005" | .control.socket_path = $socket | .logger.outputs |= map(if .type == "File" then .file_prefix = "node5.log" else . end)' "$run/config4.json" > "$run/config5.json"
nohup env TYCHO_BIN_PATH="$bin" TYCHO_BUILD_PROFILE=release bash ./scripts/run-node.sh --dir "$run" 5 > "$run/node5.stdout.log" 2>&1 < /dev/null &
echo $! > "$run/node5.pid"
"$bin" node status --control-socket "$run/control5.sock"
```

For the restart check on the audited **default** run, use the saved shell PID for node 4 to signal its `tycho` child, wait 60 seconds, and restart with upstream `run-node.sh`. Repeat with `KILL` after the first catch-up. Sample all four `node status` values before, during, and after each outage, as in the two committed restart TSVs.

```bash
slug=d1-i1
run_name=d1-i1-a2
src="<server-workdir>/src/$slug/tycho"
bin="<server-workdir>/target/$slug/release/tycho"
run="<server-workdir>/net/$run_name"
parent=$(cat "$run/node4.pid")
child=$(pgrep -P "$parent" -x tycho)
kill -TERM "$child"                              # use -KILL for the second pass
sleep 60
for i in 1 2 3; do "$bin" node status --control-socket "$run/control$i.sock"; done
cd "$src"
nohup env TYCHO_BIN_PATH="$bin" TYCHO_BUILD_PROFILE=release bash ./scripts/run-node.sh --dir "$run" 4 >> "$run/node4.stdout.log" 2>&1 < /dev/null &
echo $! > "$run/node4.pid"
sleep 30
for i in 1 2 3 4; do "$bin" node status --control-socket "$run/control$i.sock"; done
```

For transfers on that audited default run, use the upstream `giver.py` with the server's working Python 3.11 venv. The test helper is already deployed at `<server-workdir>/net/wallet-transfer.py`; its committed source is `v2/runs/d1/wallet-transfer.py`. The first source wallet was funded before it sent either of the latter messages.

```bash
slug=d1-i1
run_name=d1-i1-a2
src="<server-workdir>/src/$slug/tycho"
bin="<server-workdir>/target/$slug/release/tycho"
python="<server-workdir>/net/venv311/bin/python"
run="<server-workdir>/net/$run_name"
umask 077
"$bin" tool gen-key > "$run/fresh-mc-key.json"
pub=$(jq -r .public "$run/fresh-mc-key.json")
addr=$("$bin" tool gen-account wallet --pubkey "$pub" --balance 0 | jq -r .account)
mc_wallet="-1:$addr"
"$python" "$src/scripts/giver.py" --rpc http://127.0.0.1:8001/rpc --sign "$src/keys.json" -- "$mc_wallet" 10
"$bin" tool gen-key > "$run/fresh-base-key.json"
pub=$(jq -r .public "$run/fresh-base-key.json")
addr=$("$bin" tool gen-account wallet --pubkey "$pub" --balance 0 | jq -r .account)
base_recipient="0:$addr"
"$python" "$src/scripts/giver.py" --rpc http://127.0.0.1:8001/rpc --sign "$src/keys.json" -- "$base_recipient" 5
"$bin" tool gen-key > "$run/fresh-mc-recipient-key.json"
pub=$(jq -r .public "$run/fresh-mc-recipient-key.json")
addr=$("$bin" tool gen-account wallet --pubkey "$pub" --balance 0 | jq -r .account)
mc_recipient="-1:$addr"
"$python" "<server-workdir>/net/wallet-transfer.py" --key "$run/fresh-mc-key.json" --src="$mc_wallet" --dst="$mc_recipient" --amount 1 --rpc http://127.0.0.1:8001/rpc
"$python" "<server-workdir>/net/wallet-transfer.py" --key "$run/fresh-mc-key.json" --src="$mc_wallet" --dst="$base_recipient" --amount 1 --rpc http://127.0.0.1:8001/rpc
```

To sample: `"$bin" node status --control-socket "$run/controlN.sock"` gives MC height and validator membership, and `"$bin" node list-blocks --control-socket "$run/controlN.sock"` gives stored MC and shard block IDs. `v2/runs/d1/rotation-monitor.sh` is a slug/run-parameterized server-side sampler; a copy is already deployed at `<server-workdir>/net/rotation-monitor.sh`. Launch it with `nohup bash <server-workdir>/net/rotation-monitor.sh d1-i1 <run-name> 60 10 > "$run/monitor.stdout.log" 2>&1 < /dev/null &` and save `$!` to `"$run/monitor.pid"`. Its output is `rotation-samples.tsv`. Use `tycho tool bc get-param --raw-value --rpc http://127.0.0.1:8001/rpc 34` for the on-chain vset cell and config seqno. To sample balances consistently, query each node with `tycho node get-account --parse --addr <address> --control-socket <socket>`.

At run end, SIGTERM each `tycho` child of the PIDs saved in `nodeN.pid` and `electN.pid`, then stop the parent shells and monitor. Confirm `pgrep -u "$USER" -ax tycho` returns nothing. No run was left active.

## Surprises and limits

- The audited build embeds different system contracts and enforces stricter genesis validation, but both default and short-election genesis generation passed; no procedural fork was needed.
- `scripts/build-node.sh` prints a path inside the source checkout even when `CARGO_TARGET_DIR` is exported by `remote-cargo.sh`; that printed path is not the built binary. `TYCHO_BIN_PATH` must point to `<server-workdir>/target/<slug>/release/tycho` for upstream scripts to avoid rebuilding.
- `remote-cargo.sh` excludes `.git`; build warnings said the version could not be determined from Git. Source commit identities above were read from the local checkouts.
- The server's Python 3.14 lacks `ensurepip`; a venv created without pip and `nekoton==0.1.24` segfaulted on import. A managed Python 3.11 installed under `<server-workdir>/net/python/`, with `nekoton==0.1.24` in `<server-workdir>/net/venv311/`, worked. No system packages were installed.
- `giver.py` needs a `--` separator before a negative-workchain positional address: `giver.py --rpc ... --sign "$src/keys.json" -- '-1:<address>' 10`. The first attempt without `--` exited 2 at argument parsing; no transfer was submitted.
- `EverWallet.from_address` suppresses StateInit on an undeployed wallet; that first fresh-wallet send expired. `wallet-transfer.py` constructs `EverWallet` from the key and workchain, verifies the derived address, and successfully activated the funded wallet. The recipient addresses remained `Uninit`; the base recipient received 3 nanotokens less than the nominal second 1-token transfer due to delivery fee. All four nodes agreed on the values.
- With 180-second election periods, `elect run` waited across a later open window after its first successful stake. `elect once` submitted all four later stakes and both networks completed two rotations. This is an operational timing interaction; no upstream script or product source was patched.
- Full node logs, databases, and all keys stay on the server under the four run directories. Only small RESULT files, samples, and log excerpts were copied to `v2/runs/d1/`.

Local commits on `audit/v2`: `f8bf12fc5` (baseline), `38c03b900` (audited bring-up and restart), `8537ceda3` (transfers), `8c2871b6f` (baseline rotations), `747b31cf3` (audited rotations and joiner). The handoff file itself is outside the task's commit boundary and is intentionally left uncommitted.

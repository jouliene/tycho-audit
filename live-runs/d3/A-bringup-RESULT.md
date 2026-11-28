# Part A bring-up checkpoint

**Status: PASS for four-node start, transfers, two rotations and joiner; Part A overall FAIL due to the separate clean-restart finding.**

Release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7` (`<server-workdir>/target/rc2/release/tycho`). Source: Tycho `f1236188d` and all four sibling repositories at `audited/v1.0.0-rc2`.

Run `d3-rc2-main-a4` on the test server used `global_id=-20261128`, four validators, 180-second elected period, and short proposal TTLs. All four reported the same MC block ID at height 3, then all reported height 12 and `is_synced=true, in_current_vset=true`. All four election clients submitted 30,000-token stakes in the first election, totaling 120,000 tokens; the embedded elector reported four members and `failed=false`.

The embedded elector and config contracts rotated the on-chain validator set at key block 35 (`9738efe2…` → `c177e73c…`) and key block 86 (`c177e73c…` → `d7469389…`). The four validators advanced together to MC 97 before the clean-stop experiment. A fifth node with a fresh key and empty DB was started after rotation 1. It reported `is_synced=true` at MC 54 and 89 and `in_current_vset=false`; its log later reached MC 140 during the restart-failure observation. See `rotation-samples.tsv` and the server's node 5 log.

The giver funded a fresh masterchain wallet with 10 tokens and a base-workchain recipient with 5. The new MC wallet sent 1 token to a second MC address and 1 to the base recipient. Every validator reported the same final balances: MC source `7,793,919,154`, MC recipient `1,000,000,000`, base recipient `5,999,999,999` nanotokens. Transfer hashes are in server logs `transfer-*-giver.log` and `wallet-*-transfer.log`; sampled balances are in `transfer-final-balances.tsv`.

The source scripts need operator adjustments before generation: `gen-account wallet --allow-legacy`, a 1,000,000-token giver (the old 1,000,000,000-token giver exceeds the frozen validator gas envelope), removal of `minter_public_key` because param 2 is absent, explicit nonzero `global_id`, and `legacy_wallet=true` in election configs. Exact commands are in `prepare-network.sh`.

Setup attempts `a1`, `a2`, and `a3` stopped before a node was started: missing legacy-wallet selection, missing param 2 with a minter key, and excessive genesis supply respectively. They are operator-tooling compatibility issues, not live-network failures. No node process from those attempts was started. Full logs for `a4` are at `<server-workdir>/net/d3-rc2-main-a4/node[1-4].stdout.log`.

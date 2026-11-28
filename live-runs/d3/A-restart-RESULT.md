# Part A clean restart: finding

**Result: FAIL.** Release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho `f1236188d` and all four sibling repositories at `audited/v1.0.0-rc2`.

On `d3-rc2-main-a4`, after complete validator-set rotations at key blocks 35 and 86, validator 4 was cleanly stopped at 17:43:25 UTC when all four were at MC 97 with the same block ID. The three remaining validators reached MC 112 during the 60-second outage. The same release binary restarted validator 4 at about 17:44:25 UTC. Its process aborted after approximately one second, before the control endpoint became available. At +30 seconds, nodes 1–3 were at MC 119 and node 4 was unavailable; at +60 seconds, nodes 1–3 were at MC 127 and node 4 was still unavailable. The three survivors had the same sampled block ID. See `restart-term-node4.tsv`.

The node 4 panic was at `consensus/src/dag/dag_round.rs:104:65`: `1 peers is not enough to run consensus for Round(4)`. The panic was logged in the `rounds{since=1149}:round{current=1149}` span at 17:44:26.082426 UTC. The local excerpt and all-node error summary are in `a4-failure-log-summary.txt`. Full server logs: `<server-workdir>/net/d3-rc2-main-a4/node[1-5].stdout.log` and `node[1-5].log.*`; databases remain there. The scenario was stopped after capture. `stop-network.sh` reported no remaining `tycho` processes.

The `kill -9` restart, governance acceptance and remaining Parts C–F were not attempted on this failed network. The ordinary proposal for p40 had reached one win with four votes after the second rotation; the no-vote critical master-key-removal proposal had been created and delivered, but expiry was not observed before stopping. These are incomplete governance observations, not PASS claims.

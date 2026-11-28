# D3: validator restart after observable block GC

**PASS for the RC2 runtime; post-measurement harness error corrected.** Fresh
four-validator network `d3-rc2-d3-gc-a1`, global ID `-20261203`, ran the
frozen RC2 binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
The node config set `BeforeSafeDistance`, `safe_distance=32`, `min_interval=5s`;
the RC2 code enforces an effective minimum distance of 100. All nodes had the
same initial MC 3 block ID.

The full `node list-blocks` enumeration on node 4 showed its minimum stored
positive MC seqno stay at 1 through MC 99, then rise to **2 at MC 102** at
21:56:34 UTC. This is the observable pruning gate. Node 4 was cleanly stopped
and relaunched on the same database at 21:56:34–35. It initially had no
control response, then reported the same MC 104 block ID as nodes 1–3 at
21:56:40. The restored node's log contains `restore_queue` and
`clear_uncommitted_state` during startup. The subsequent block comparison had
**108 common stored keys, zero mismatches**. No node logged a panic; node 4
had zero `block_mismatch: true` lines.

The runner reached its success snapshot, but its `copy_all_logs` function
used `local tag=$1 destination="$evidence/logs-$tag"` under `set -u`;
expansion of `$tag` in the same declaration raised `tag: unbound variable`
after the RC2 checks had passed. It also broke the failure trap, leaving
the network running. I manually copied the complete stdout and file logs
from all four nodes into `part-d/d3-gc-restart/logs-success/`, wrote the
outcome and harness-error records, and invoked `stop-network.sh`. The final
server process check found zero Tycho processes. The script now assigns
`destination` on the following line; `bash -n` and its `mock-verify` pass.

Compact status, GC progress, comparison, and queue-restore excerpt:
`v2/runs/d3/D-evidence/d3-rc2-d3-gc-a1/d3-gc-restart/`. Full node logs,
snapshots and databases remain on the server under
`<server-workdir>/net/d3-rc2-d3-gc-a1/`; complete copied logs are in that run's
`part-d/d3-gc-restart/logs-success/` directory. `compare-blocks` establishes
agreement for common stored keys only; the earliest pruned keys were absent
from the live comparison by design.

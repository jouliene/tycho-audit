# D4: cold boot after two rotations with an existing peer down

**FAIL.** Fresh four-validator election network `d3-rc2-d4-cold-a1`, global ID
`-20261206`, used the frozen RC2 binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
The first and second validator-set changes were at key blocks 35 and 86;
the four validators agreed on MC 88 immediately before the test.

At 22:19:53 UTC node 1 was stopped. It is the first configured bootstrap
peer, `127.0.0.1:20001` with peer ID
`cc7089ecdd97483a6acff37ebb1cf665d7cc14d72c82c6bbe747dc8426af9214`.
A fresh fifth node with an empty DB started while it was down. Its journal
reported a key-block-ID download timeout at 22:19:56, then resolved validator
peers including node 1's ID, and panicked at 22:19:59 in
`consensus/src/dag/dag_round.rs:104:65` with
`1 peers is not enough to run consensus for Round(4)`.
The backtrace runs through `DagFront` construction and the consensus engine's
recovery path. It shows the peer-count assertion during recovery; it does not
establish whether the down peer caused that state.
The journal does not identify which peer served the timed-out request, so
the direct query to node 1 cannot be proven. The configured first bootstrap
peer was down throughout the cold start.

Node 5 offered no working control status and did not catch up. Nodes 2–4
remained live and agreed on MC 115 at the failure snapshot. The test was
terminated after the panic and the network stopped; no Tycho process remained.
The action's `outcome.tsv` records generic `terminated` because the operator
ended its 600-second wait after observing the panic; the node journal is the
failure evidence.

Compact evidence is in `D-evidence/d3-rc2-d4-cold-a1/d4-cold-joiner/`,
including the pre-test and failure status, catch-up samples, rotation
samples, event timing, and node 5 panic excerpt. Full stdout and journals
for all five nodes are on the server at
`<server-workdir>/net/d3-rc2-d4-cold-a1/part-d/d4-cold-joiner/logs-failure/`;
the databases remain in that run directory. This is the same panic signature
as Part A's clean restart after two rotations, reached here during cold boot.

# D1 validator batch: first timing attempt

**Input not delivered; no RC2 runtime verdict.** Fresh election network
`d3-rc2-d1-validator-a1`, global ID `-20261202`, used frozen RC2 binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
All four election clients submitted stake. Validator 4 had collated in the old
epoch and was cleanly stopped at MC 24 while p34 had key-block seqno 0 and
representation hash `57fef3914f952fc804da1f3591b7dc03d3262e39a2ce2aad5ba132929592a35c`.

The outer timing loop saw the first subsequent key block at MC 30 and three
live validators reached MC 32. But p34 at the key block had **the same hash**;
the validator set had not changed. The `batch-resume` gate correctly refused
to start node 4 (`config p34 did not change`), saved snapshots and complete
logs, and stopped the network. This is a test-input timing miss, not a node
restart failure. The next fresh attempt must wait for a changed p34 hash,
not merely a positive key-block seqno, before resuming after `K+2`.

Compact evidence: `D-evidence/d3-rc2-d1-validator-a1/d1-validator-batch/`.
Full node and election logs, plus failure copies, remain under
`<server-workdir>/net/d3-rc2-d1-validator-a1/`. Zero Tycho processes remained.

# D1a: old-epoch validator catches a session-changing key block in a batch

**PASS.** Fresh election network `d3-rc2-d1-validator-a2`, global ID
`-20261204`, used frozen RC2 binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
All four repository election clients submitted stake. Node 4 had produced
blocks in the initial epoch (26 `Start collating block` lines before its stop).

At 22:04:40 UTC, node 4 was cleanly stopped at MC 24 while config p34 had
key-block seqno 0 and representation hash
`9956f861b3eddb82d5045d96b48e9d4762426211858c9f68c683a0fde65a058e`.
Three live validators reached a non-session-changing key block at MC 30;
the watcher correctly ignored it. p34 then changed to
`4b777b77c715f097b8a9e2dcd84136c241f5ac8afbb5a742b42b3258b53d4076`
at **key block 35**. Node 4 was relaunched on the same database only after
the live network reached **MC 37**. Its first status call was unavailable;
five seconds later it reported the same **MC 38 block ID** as nodes 1–3.
The comparison found **40 common stored block keys and zero mismatches**.
Node 4 logged queue restoration and no panic.

The first setup attempt `d3-rc2-d1-validator-a1` ended before the session
change because its outer watcher stopped at the non-session key block MC 30;
the harness correctly refused that input. See `D1-validator-attempt1-RESULT.md`.

Compact evidence: `D-evidence/d3-rc2-d1-validator-a2/d1-validator-batch/`.
Full logs and databases: `<server-workdir>/net/d3-rc2-d1-validator-a2/`;
the action copied all four node logs under
`part-d/d1-validator-batch/logs-success/`. The run stopped with zero Tycho
processes left. Agreement covers common stored keys; this check does not
assert equality for any already missing or node-private block.

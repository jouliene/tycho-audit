# D1b: nonvalidating fifth node catches a session-changing key block in a batch

**PASS.** Fresh election network `d3-rc2-d1-joiner-a1`, global ID
`-20261205`, used frozen RC2 binary SHA-256
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
All four election clients staked in the first election. p34 changed at key
block **35** to hash
`33f7dc00d07b21944246f5d8cdd9d9c73c556800bc5aebce4cdfe8aa71cef577`.
A fifth node was then created with fresh keys and an empty DB. Its status at
MC 38 was `is_synced=true`, `in_current_vset=false` and agreed with the four
validators. Four `elect once` commands subsequently returned `Participating`
for the next election; their CLI output is preserved locally.

Node 5 was cleanly stopped at **MC 70** before the second rotation. An
intervening key block at MC 80 left p34 unchanged and was ignored. p34 then
changed to
`87df42708bfba2fafc1bd3e5ea8f4185e21cd6e3fe9bfc3a4e39a5fad2424862`
at **key block 86**. Node 5 was relaunched on its existing database only
after validators reached **MC 88**. At the first sample its control socket
was unavailable; five seconds later it matched all four at the same
**MC 89 block ID**. There were **94 common stored block keys and zero
mismatches** across all five nodes. Node 5 logged queue restoration and no
panic. The action stopped the network with zero Tycho processes left.

Compact evidence: `D-evidence/d3-rc2-d1-joiner-a1/d1-joiner-batch/`,
including its prebatch status, p34 samples, election CLI outputs, catch-up
samples and block comparison. Full logs and databases remain on the server
under `<server-workdir>/net/d3-rc2-d1-joiner-a1/`; full logs from all five nodes
were copied to `part-d/d1-joiner-batch/logs-success/`. Agreement is for
common stored keys only.

This PASS does not erase Part A's separate clean-restart panic of validator 4
after two completed rotations. The D1 validator subcase restarted across the
first session change, and this subcase concerns a nonvalidator across the
second change; their histories and roles differ from the Part A failure.

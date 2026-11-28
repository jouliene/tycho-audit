# Part A SIGKILL restart

**Result: PASS on a fresh default network.** Release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho and all four sibling repositories at `audited/v1.0.0-rc2`.

Run `d3-rc2-kill-a1` used four validators and nonzero `global_id=-20261129`. All four had the same MC 5 block ID before SIGKILL of validator 4. During its 60-second outage, the other three reached MC 19 with the same ID. At 30 seconds after restart, all four had the same MC 28 block ID. At 60 seconds, all four had the same MC 36 block ID. The source numbers and full IDs are in `restart-kill-node4.tsv`; full logs are at `<server-workdir>/net/d3-rc2-kill-a1/node[1-4].stdout.log` on the server.

This PASS does not erase the separate clean-restart panic after two rotations in `A-restart-RESULT.md`; the two experiments had different epoch histories.

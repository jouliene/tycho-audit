# Parts E2/E3: external-message gaps and same-message repetition

**PASS on frozen RC2.** On the 64,020-cell account in
`d3-rc2-large-e1-a1`, the harness submitted 179 distinct external-message
BOCs, with deliberate exact-copy re-sends through all four loopback RPC
endpoints. The eight E3 trials alone sent each BOC in three concurrent waves
to all four RPCs (96 submissions total, zero curl failures) and each produced
exactly one transaction. Across all E2/E3 messages, the complete paginated
account history confirmed exactly one transaction per message hash: no
missing, multiply executed, or aborted target transactions. All four RPCs
returned the same destination transaction and its same block ID after the
test. The history scan completed in three pages with 297 unique transactions
(including earlier account traffic).

Node 4 was suspended by `SIGSTOP` for 30, 120, and 360 seconds while the
stream continued, then resumed with `SIGCONT`. It caught up **without a
restart** after 10.621, 11.057, and 10.268 seconds respectively, reaching
the same MC heights 185, 232, and 347 as the healthy nodes. The three nodes
that were never suspended had no stored masterchain block-ID mismatch at
any captured gap snapshot. The resumed node also agreed with all four at
every caught-up snapshot. During the 360-second pause a separate live
comparison found 384 common stored keys among nodes 1–3 and zero mismatch;
after the full scenario, all four had 565 common MC/shard keys and zero
mismatch.

The suspended endpoint naturally returned some curl failures during its
pause (30 s: 9/108 submissions; 120 s: 36/216; 360 s: 107/500); the other
RPC submissions and post-recovery confirmations delivered the messages.
Node 4's log showed queue sync-to-applied-block processing on resume, but no
`block_mismatch: true` line and no panic in any gap window. This is a recorded
sync path, not a restart. The overall analyzer result was `overall_pass=true`.
`E2-gap-recovery.tsv` gives exact signal and catch-up durations, and
`E2-gap-log-counters.tsv` records log scans.

Frozen RC2 node binary SHA-256:
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
Separate generator SHA-256:
`21ab88d30991b7ee8c0b995dfbf41c11ff706c51ac3ed85aed48058fb7a82c2f`.

Local evidence: `E2E3-evidence/` contains the analyzer summary, expected
message hashes, 920 RPC submission rows, 716 destination confirmations,
transaction block lookups, status/event samples, and the complete 297-row
transaction history scan; `E2-gap360-live3-comparison.json` and
`E2-final-comparison.json` contain independent stored-ID comparisons.
Full raw RPC responses, snapshots, node-4 logs for each gap, all four node
logs, and databases remain under
`<server-workdir>/net/d3-rc2-large-e1-a1/`. The network was stopped after the
final comparison; zero `tycho` processes remained.

The control snapshots and common-key comparison cover stored block keys,
not blocks already pruned or never stored by a node. The log scan did not
isolate each queue sync operation; it establishes the presence of the sync
path and absence of the explicit mismatch flag/panic in these windows.

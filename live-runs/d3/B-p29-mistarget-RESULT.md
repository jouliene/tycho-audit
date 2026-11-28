# Isolated matrix case 75: test-input targeting error

The first isolated runner stopped after case `p29-sync-support-one` (index 75)
with an `unexpected or partial admission rejection` result. This was a harness
expectation failure, not an admission failure or chain divergence. All four
RC2 validators rejected the same candidate at masterchain block 4 with:

`config param 29: max_total_rounds() must include at least two TopKnownAnchors`

The runner expected the later `sync_support_rounds must include` guard. The
generated candidate set only `sync_support_rounds=1`; under the default p29
values (`max_consensus_lag_rounds=210`, `commit_history_rounds=20`,
`deduplicate_rounds=140`), `max_total_rounds()` was 371, below the first guard's
420 requirement. The candidate was correctly rejected by an earlier guard.

The generator now also sets `deduplicate_rounds=190`. Its calculated
`max_total_rounds()` is 421, satisfying the earlier guard while
`sync_support_rounds=1` still violates the next guard (minimum 2). The
corrected case and the unrun remaining labels must execute in a **new**
isolated result root, because the first root pins the original generator hash.
This preserves the original attempt and its complete logs.

The corrected `p29-sync-support-one` candidate has now **PASS**ed in the new
root at masterchain block 4: all four validators emitted the intended
`sync_support_rounds must include` rejection, the active config and key-block
seqno remained unchanged, and the chain continued in agreement. Its row is in
`B-isolated-v2-results.tsv`; full evidence is under
`<server-workdir>/net/d3-config-isolated-v2/cases/075-p29-sync-support-one/attempt-1/`.

First-root evidence:

- `<server-workdir>/net/d3-config-isolated/cases/075-p29-sync-support-one/RESULT.tsv`
- `<server-workdir>/net/d3-config-isolated/cases/075-p29-sync-support-one/attempt-1/config-matrix/isolated/node[1-4]-rejections.log`
- Full `node[1-4].stdout.log` in that archived attempt directory.
- Stop log reports no remaining `tycho` process.

Frozen RC2 binary SHA-256:
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.

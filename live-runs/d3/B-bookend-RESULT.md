# Part B valid-after-invalid governance bookend

**FAIL on the frozen RC2 build.** A fresh four-validator default network
`d3-rc2-b-bookend-a1` (`global_id=-20261135`) ran the following sequence through
the embedded config contract and the release CLI:

1. The master key changed p14 `masterchain_block_fee` from 1,700,000,000 to
   1,700,000,001 nanotokens; it became effective at key block 5.
2. A malformed raw p1 candidate was rejected by all four validators at MC8
   (`config param 1: cell underflow`); p14 stayed at its prior valid value and
   the config key-block seqno stayed 5.
3. The master key submitted another valid p14 target of 1,700,000,002
   nanotokens through `set-param`; the
   CLI returned message hash
   `db8e3d4b1291039d6757feb1b39b2b4e9f16afc5c6a89775d6994b4106b9d48a`.
   At MC13, all four validators rejected the **same malformed p1** candidate
   again. During the runner's 120-second observation, p14 remained
   1,700,000,001 and the config key-block seqno remained 5. No later valid
   key block became effective.

Blocks continued during the failure: the four node logs show the same full
masterchain block ID at MC46; three nodes reached MC47 by shutdown. The
runner stopped the network, and a post-stop check found zero `tycho`
processes. This is a governance availability finding after an invalid
master-signed candidate, not a consensus halt. The direct observation is that
the old p1 candidate was re-proposed at MC13 while the valid p14 message did
not become active; the exact config-contract internal transition was not
instrumented.

Frozen RC2 binary SHA-256:
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
All five source checkouts in `v2/work/rc2` are tagged `audited/v1.0.0-rc2`;
node commit `f1236188d`.

Local compact evidence:

- `B-bookend-results.tsv` (PASS valid-before; PASS p1 rejection; FAIL valid-after)
- `B-bookend-valid-after.json` (CLI message hash, p14 and seqno before/after)
- `B-bookend-rejections.tsv` (all four reject p1 at MC8 and MC13)
- `B-bookend-mc46.tsv` (identical full block ID on all four)

Full logs and server evidence: `<server-workdir>/net/d3-rc2-b-bookend-a1/node[1-4].stdout.log`
and `<server-workdir>/net/d3-rc2-b-bookend-a1/config-matrix/`, including copied
full node logs, candidate BOCs, CLI output, and raw/parsed config snapshots.
The runner did not attempt the final restoration after the valid-after failure;
it stopped the failed scenario as required.

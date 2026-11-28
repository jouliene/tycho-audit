# Tycho v1.0.0 production audit — final report

Date: 2026-11-28. Subject: the audited Tycho v1.0.0 release, frozen as tag `audited/v1.0.0-rc3` in five repositories. The full live-network certification ran on the previous release candidate, `audited/v1.0.0-rc2`; rc3 differs from it only by the changes in section 1.

> **Publication note.** This is the audit's final report as of 2026-11-28, published with these changes only: commit ids of the fix series are replaced by their published ids and linked; local paths and host names are removed; links point to the files that are included in this repository. Commit ids that are not linked (for example the frozen `audited/v1.0.0-rc3` commits in section 1) belong to the audit's unpublished working history; the published history is the per-problem series indexed in [SERIES.md](SERIES.md) (branch `audit-fixes` of each fork), and the published release is branch `audited`, tag `audited-v1.0.0` ([RELEASE.md](RELEASE.md)). The report cites the audit's working archive (ledger, status file, task briefs, session handoffs, reviews, raw run evidence); that archive is not part of this publication, except the run results and three run handoffs in [live-runs/](live-runs/). Section 10 describes the state before publication; the series and the release have since been published as described in [FOR-MAINTAINERS.md](FOR-MAINTAINERS.md).

## How to read the evidence statements

Every claim about a defect or a fix in this report carries one of four evidence levels:

| Level | Meaning |
|---|---|
| **Demonstrated on a live network** | Reproduced on a private four-validator Tycho network on the dedicated test server: the unfixed upstream build failed, and the fixed build continued. Unless stated otherwise, the fixed build in those runs was an integrated line that came before the frozen release candidate (section 7 lists the runs on rc2 itself). For a problem that is not fixed in code, it means the failure itself was reproduced on such a network. |
| **Reproduced by a test** | An automated test (unit, integration, component, or contract-emulator test) failed on the unfixed code and passes on the fixed code. A component test exercises one subsystem, not a running network. |
| **Confirmed by independent code review** | A reviewer from a different AI family than the author read the code path end to end and agreed. No executed reproduction is recorded. |
| **Inferred** | Follows from reasoning or estimation. It was not executed, or the size of the effect was not measured. |

"Upstream" means the public Broxus releases: node `v1.0.0` (`0212f725`), tycho-types 0.3.6, tycho-vm 0.3.7, tycho-crypto 0.4.0, and cassadilia 0.4.7 (the version that node v1.0.0 locks).

---

## 1. Summary

**What was audited.** Tycho v1.0.0 is a TON-family blockchain node written in Rust. The audit covered the node and its command-line tools; the system contracts (config, elector, slasher) written in the Tolk language; the libraries tycho-types, tycho-vm with its transaction executor, and tycho-crypto; and the cassadilia blob store. The work started from a three-week campaign by another AI system. This audit independently re-checked every unit of that campaign, found and fixed further defects, and froze the result.

**Verdict.** The code work is finished and frozen at rc3. Upstream v1.0.0 is not fit to launch a production network. It contains several defects that one ordinary user, one peer, or one validator can use to stop every validator or to exhaust nodes. Five halting defects were shown stopping a live test network. Three of them need no privilege, and two need a governance action. All defects found that an outsider or a single validator can trigger have been fixed or reduced to a stated residual (section 8).

The full live certification ran on rc2 (section 7). Normal operation, a 60-minute soak, all five hostile inputs, large state, external-message deduplication and all six misbehaving-validator modes passed. It also failed in four places, which the follow-up analysis traced to four problems:

- a validator whose own process pauses for about 10 seconds can ban its honest peers for 24 hours and silently stop taking part in consensus (upstream; rc3 shortens the default ban to 2 minutes);
- the whole network halts for good if the validator set changes twice within about 1,210 consensus rounds, about 6 minutes on the test network (upstream; **not fixed in code**; kept away by operating rules);
- a node restarted or joined in the first minutes after the consensus start, once two validator-set changes exist, crashes at start-up until its own state passes that window (upstream; **not fixed in code**; unreachable with elected periods of hours);
- a configuration value that the config contract stores but the nodes reject freezes every later configuration change, validator rotation and elections. This is a side effect of this audit's own fix for the configuration-change halt; upstream halts every validator instead. rc3 adds checks in the command-line tool and an elector recovery, but the node behaviour is unchanged (section 4).

No way was found for an outsider or for another single validator to trigger any of the four. For the paused-validator ban this rests on the live runs: honest validators did not ban each other under any of the six misbehaving-validator modes tested, and the ban appeared only after the validator's own process had been paused. Whether a peer can provoke it without such a pause was not tested further. rc3 differs from rc2 only by the three contained changes listed below and one test fix. The shortened live rerun of rc3 passed in all five parts: on a live four-validator network each of the three changes did what it claims, and normal operation, rotation and a 20-minute soak were unaffected (demonstrated on a live network; section 7, [`live-runs/d3/RC3-rerun-RESULT.md`](live-runs/d3/RC3-rerun-RESULT.md)).

The audited release candidate is **ready for launch on two conditions**:

1. the launch parameters in section 9 are set;
2. the operating rules in section 9 are followed.

Defects that need the master key or a passed governance vote were not all closed. Under the audit's stop rule they became operating rules and backlog.

**Frozen versions** (from the internal manifest `RELEASE-rc3.md`; the commit ids in this table belong to the unpublished working history, and the published equivalents are in [RELEASE.md](RELEASE.md)). Only the node changed between rc2 and rc3; the four libraries carry the rc3 tag on their rc1 and rc2 commits.

| Repository | Upstream base | Frozen commit (tag `audited/v1.0.0-rc3`) | Commits over base |
|---|---|---|---|
| `tycho` | `0212f725` | `c406f588cedec231160851b19b81a5df750cacc1` | 226 |
| `tycho-types` | `a73951a0` | `fe94c1e79420e1f51703872b4eea1aa6d3c85791` | 19 |
| `tycho-vm` | `2fdfd29f` | `62371439ff35a5a552e3d44965b3045b05bd1f01` | 29 |
| `tycho-crypto` | `460c08e` | `60e754c4f83c681acc9c39359ab68be74ef1054b` | 3 |
| `cassadilia` | `v0.4.8` | `db9cc43365757e4f2de16cd47e5fd6b0eff135d5` | 11 |

- Node `Cargo.lock` SHA-256 (unchanged since rc2): `4d4e2e933df444f900c41a2e77d097c084ecff7ad523e7d4a4f4a0871c0987dd`.
- Toolchain: Rust 1.99.1. Release binary (`cargo build --release -p tycho-cli --locked`) SHA-256: `12fe232e3a5074f50b44e6243bef4d2ec81b5704dbfa6e14f37a1d742473cbf3`.
- Embedded contract binaries (SHA-256): config `c7865f0b…73aa` and slasher `3cb00789…6826` (unchanged); elector `75ffaece…966e` (**changed in rc3**). Full values and code roots are in section 5.

**What rc3 changes** (node repository, 7 commits over rc2; `RELEASE-rc3.md`; in the published series they are [`77b23aadd1`](https://github.com/jouliene/tycho/commit/77b23aadd10c45f910449d6e1eaa05428fb98fcb), [`418e8d5a4b`](https://github.com/jouliene/tycho/commit/418e8d5a4b7d717aa112e990e2718ace54d650ab), [`a008ee7dc5`](https://github.com/jouliene/tycho/commit/a008ee7dc555c3af5b19bc4cf68ce846388f748c), [`ac97a2e31d`](https://github.com/jouliene/tycho/commit/ac97a2e31d896ddb4e497c75e99c5ed49efcd969) and [`ddfc918e14`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8), the rebuilt elector is in [`9188af4a36`](https://github.com/jouliene/tycho/commit/9188af4a36f67839df238bac99be37a1bbe131e3), and the test fix is folded into [`8974aeec3f`](https://github.com/jouliene/tycho/commit/8974aeec3f009b6c9126e2df06246f0bb6640e25)):

| Change | Why | Where it acts |
|---|---|---|
| The default ban for a peer that reaches the query limit is 2 minutes instead of 24 hours | A briefly paused validator banned honest peers for a day | Node runtime: one default value. A node configuration file that already lists the ban table keeps its own values |
| The command-line tool checks `set-param`, proposals and votes with the node's own admission rule before sending; `tool bc check-config` reports whether nodes accept the stored configuration; direct writes of parameters 32–37 need `--allow-validator-set` | A stored value that nodes reject froze governance and rotation | Command-line tool only |
| The elector clears a finished election whose stake record was already released | After a late repair the elector never announced another election | Elector contract, for new networks; an existing network needs an elector code upgrade |
| A collator queue test waits for a background compaction before teardown | The test hung in 4 of 300 runs | Test only |

**The most serious problems in upstream v1.0.0.**

| Problem | Who can trigger it | Effect | Evidence |
|---|---|---|---|
| One external message carrying a crafted shared-library dictionary | Anyone who can send an external message (needs one funded, uninitialised masterchain account at the matching address) | Block production stalls. At full depth no masterchain block for 5 minutes, and no recovery after restart | Demonstrated on a live network |
| A block that compresses more than tenfold | Anyone who can send an external message | Every node fails to archive its own block and exits. Restart fails. New nodes cannot fetch the block | Demonstrated on a live network |
| A message to a variable-length masterchain address | Any contract author | All validators exit, and exit again after restart | Demonstrated on a live network |
| An invalid configuration update | The master-key holder, or one passed governance proposal | Every validator halts deterministically. No recovery by restart | Demonstrated on a live network |
| Fee burning set to its full value | Governance, followed by any ordinary transfer | All validators exit, and exit again after restart | Demonstrated on a live network |
| Block responses not bound to the requested block id | Any peer serving blocks | A wrong but well-formed shard block is accepted | Confirmed by independent code review |
| Far-future consensus points, and references to missing points | One validator | Unbounded memory growth on every honest node; download slots held so that honest nodes stall | Reproduced by a test (component level) |
| Zero master key in the in-tree Tolk config contract | Anyone, once the master key has been removed | Anyone can sign configuration changes | Reproduced by a test (contract emulator). v1.0.0's own genesis does not deploy this contract |
| Two validator-set changes closer than `max_total_rounds` consensus rounds | Governance (a direct validator-set write near another set change), or a launch with an elected period below about 6 minutes | All validators exit; on the audited build they exit again after restart. **Not fixed in code** | Demonstrated on a live network (upstream and rc2) |
| A validator's own process paused for about 10 s | The validator's own host (no remote party needed) | It bans honest peers for 24 h and stops producing consensus points while its status looks healthy. rc3 shortens the ban to 2 min | Demonstrated on a live network (upstream and rc2) |

**What the owner must do before launch.**

1. **Build from the rc3 tags and confirm the hashes** in sections 1 and 5. The elector hash is new in rc3.
2. **Set the launch parameters deliberately** (section 9):
   - a unique non-zero network id;
   - a strong master key held in cold custody, and kept for the life of the network;
   - an elected period measured in hours, never minutes;
   - `min_stake` of at least the maximum reachable supply divided by 1,095;
   - `max_validators` no higher than 400;
   - at least 13 funded validators ready for the first election;
   - in every validator's node configuration file, a 2-minute ban for a reached query limit if the file lists the ban table.
3. **Rehearse the exact genesis on a private test network**: one governance proposal through to acceptance, and a full election and rotation. After launch, rehearse every configuration change the same way first, and after it executes confirm it with `tool bc check-config` and a new key block.
4. **Follow the operating rules** in section 9. In particular: never write validator-set parameters directly; treat any rejected configuration as an incident with a deadline; watch each validator's own consensus points, not only block height; use only a trusted S3 endpoint; give each node its public address explicitly.

---

## 2. How the audit was run

The audit relied on cross-checking between AI families, on tests run on a dedicated server, and on live networks. It ended with blind hunts on the frozen code.

- **Cross-family verification.** Fixes written by OpenAI Codex sessions were reviewed by Claude reviewers. Findings and fixes produced on the Claude side were verified by Codex sessions. Nobody certified their own work, and every verdict in the ledger comes from a reviewer other than the author.
- **Blind first.** Each reviewer first judged the commits from the code alone: is the defect real, who can trigger it, is the fix correct and minimal, does it add a new way to halt the node. Only then did the reviewer read the earlier campaign's reports and reconcile with them. Claims from earlier reports were treated as hypotheses.
- **Severity scale.** Critical: remote safety break, theft or creation of funds, or remote crash of validators without privileges. High: halt or serious corruption that needs some privilege or specific conditions. Then Medium, Low, Informational. Severities in this report are the independent reviewer's.
- **Tests.** All builds and test suites ran in one serialized lane on a dedicated test server, using Rust 1.99.1 and the upstream test runner (`cargo nextest`). Reviewers did not compile, except that the rc3 reviewer rebuilt the contracts and ran the contract tests. On rc2 the node suite passed 638 tests with 5 skipped, the consensus crate passed 70/70 in each of five runs, and lint and format checks passed. On rc3 the node suite passes 641 tests with 5 skipped, lint and format pass, the contract tests pass (7 suites, 72 tests), and the contract rebuild check passes.
- **Live networks.** Private four-validator networks were run on loopback on the test server with upstream's own scripts. The baseline and the audited build were compared side by side.
- **Final blind hunt.** The frozen first release candidate (rc1) was hunted without prior findings in view: five hunts by Codex sessions (transaction path, network, consensus, storage, contracts and genesis) and two by Claude reviewers (transaction path, consensus). The hunts found five defects that met the bar. Three further suspicions were confirmed by component tests. All eight are fixed in rc2.
- **Stop rule.** Before the final hunt the audit adopted a stop rule. Release is blocked only by a finding that an outsider or a single validator can trigger. A finding that needs governance to set an absurd parameter becomes an operating rule ("rehearse every configuration change on a test network") and a backlog item.
- **Live certification of rc2.** The frozen rc2 release binary ran on fresh four-validator test networks in six parts: normal operation, governance through the real contracts, the five hostile inputs, checks requested by the final reviews (including a 60-minute soak), measurements requested by the final hunt, and one deliberately misbehaving validator compared against honest rc1 nodes. The run took about 10.5 hours, by a Codex session. Results are in section 7.
- **Follow-up analysis.** Each certification failure was then re-run in isolation: on unmodified upstream v1.0.0 as a control, at different timings, and with recovery attempts. A separate Claude reviewer worked out from the contract code what governance can and cannot repair, and the live runs then tested its predictions. This work was started by a Codex session and finished by Claude agents when the Codex usage limit was reached; the orchestrator re-read the cited code on rc2 and on upstream.
- **How rc3 was produced.** The decision recorded in the ledger was to keep rc2 and add three contained changes, each traced to one failure, and to change nothing in the collator's session handling or the start-up path. A Codex session wrote them; a Claude reviewer, from the other AI family, reviewed them blind first and accepted them with no required changes. The one change the reviewer recommended (extend the validator-set guard to the temporary sets) was applied. The history was then squashed into one commit per problem with an identical tree. A separate Codex session traced a test that hung in 4 of 300 runs to the test itself and fixed it; the orchestrator read that diff. All five repositories were re-tagged as rc3.

---

## 3. What happened to the previous campaign's work

**Conclusion.** Of the 30 units the earlier campaign produced:

| Outcome | Units |
|---|---|
| Kept as written (squashed for upstream) | 13 |
| Kept only after rework | 8 |
| Removed (the defect was not real, or the fix was worse than the defect) | 9 |

Several of the earlier fixes would themselves have created new ways to halt the network. The records hold no quantified completion figure from the earlier campaign, so no "percent done" comparison can be made from them. Instead, the records show the following:

- **Prior candidate.** It was 87 commits on v1.0.0, including a major dependency sweep, and the campaign had reviewed its own work.
- **Rework and additions.** This audit reworked or removed 17 of the 30 units and added all of the following:
  - eleven VM/executor findings, all reproduced by tests and fixed;
  - the shared-library halt;
  - the compression-ratio self-denial;
  - the configuration-admission halt;
  - the fee-burn halt;
  - six sync and cold-boot defects;
  - five collator defects;
  - a full audit of the Tolk system contracts, which v1.0.0's genesis did not even use;
  - the tycho-types fixes;
  - five defects from the final blind hunt.
- **Size.** The node was 219 commits over v1.0.0 at rc2 and is 226 at rc3 (section 1).

| Unit (earlier campaign) | Outcome | Reason |
|---|---|---|
| Consensus: ignore broadcast rejections from non-signers | Kept | Real liveness defect (High). The multi-node stall is inferred |
| Quorum arithmetic helper | Reworked | The slasher still used the old formula. Now one shared helper |
| Duplicate validator keys rejected at parse time | Reworked | Rejecting at parse time turns an admitted bad set into a chain halt. Moved to configuration admission |
| "Black-hole" extra-currency burning | Removed | Not a defect. The change was an ungated monetary-policy hard fork |
| Mint collision made fatal | Removed | Failing closed in collation means a permanent masterchain halt that governance cannot repair |
| Value-flow extra-currency decode order | Kept | Latent, loader-only. No hash change |
| Logical-time boundary | Kept | Unreachable hardening |
| Extra-currency entry limit | Reworked | The earlier fix let any contract stall collation (5.5 s at depth 16, doubling per level). Net change against upstream is now an off-by-one fix |
| Ed25519 small-order (weak) keys | Reworked | Real, but strict-by-default silently changed VM results. Now an additive strict API, checks at verification sites, and a capability-gated VM rule |
| Swap of embedded system-contract binaries | Reworked | A silent switch from legacy to Tolk contracts inside an unrelated fix. Replaced by the owner's explicit choice and a reproducible rebuild (section 5) |
| Block id binding in block responses | Kept | Critical. The 8-line fix is correct |
| Proof signatures bound to the chain domain | Kept | Low hardening |
| Download resource bounds | Reworked | The decompression bomb was real. But the fixed 10× ratio rule could be tripped by honest data and stop sync. Replaced by absolute caps |
| Recovery after validator-set rotation | Removed | The 1,200-line fix added an abort that every validator reaches on the live path |
| Key-block session sync | Removed | No consequence found at baseline |
| Queue frontier | Kept, with follow-up | Real gap. It changes block content, so it suits a fresh genesis, not a rolling upgrade |
| Queue partition cleanup on restart | Kept | Cheap and correct |
| Garbage-collection range | Kept, squashed into the queue frontier fix | It repaired a regression that the frontier commit itself introduced |
| Signature dictionary order | Removed | Not a defect. The check is order-independent |
| Governance contracts and CLI | Reworked | The vote replay was real. Other fixes targeted Tolk code that v1.0.0 does not deploy, and the CLI port broke legacy networks. Redone after the owner's contract decision |
| Genesis library handling | Kept | Genesis tool only |
| Control-socket frame bound | Removed | The socket is local-operator only, and the 8 MiB cap was below legitimate responses |
| Control `node status` after restart | Kept | Fail-soft fix, squashed |
| Cassadilia write-ahead-log repairs (four findings) | Reworked | All four exist in 0.4.7. The earlier fixes could drop acknowledged entries or refuse logs the library itself writes. Redone on 0.4.8 |
| quinn transport lock update | Kept | Denial-of-service classes reachable by any peer |
| h2 lock update | Kept | HTTP/2 denial of service on an exposed RPC |
| lru, tokio, metrics push-gateway changes | Removed | Affected APIs unused. Tokio was later updated for a different advisory (section 6) |
| Rust 1.99.1 pin | Kept | A compiler fix applies to the release artifact |
| Forks of TLS root stores | Removed | Only the optional S3 feature uses them, and the forked root set was already stale |
| Major dependency sweep | Removed | See below |

**The dependency sweep.** The earlier candidate moved the node to new major versions of rand, sha2, ed25519-dalek, scc, syn, parking_lot and others. This was not a fix for any found problem. It rewrote production code (peer-resolver retry logic with new assertions, the validator-session concurrency API, and system-information error handling) under consensus code, and upstream would not accept it as a security change. The audited line therefore keeps upstream's own dependency graph plus targeted updates (section 6).

Sources: `LEDGER.md` tables A and B and section D; `STATUS.md` (verified facts, decision 1); `reviews/R1`–`R8`, `RX1`, `RX3`.

---

## 4. Findings in upstream v1.0.0

**Conclusion.** Upstream v1.0.0 lets an outsider stop the network in at least three independent ways, and lets governance do so with one bad parameter. It also has a family of consensus and network weaknesses that one validator or one unauthenticated peer can exploit. All rows in the first table are fixed in the frozen release, with residuals listed in section 8. Three further upstream problems were found on the live network after the code freeze; they are in the second table, and two of them are not fixed in code. Severity is the independent reviewer's. "Fixed in" gives the repository and the commit subject in the upstream series ([SERIES.md](SERIES.md), which links each subject to its published commit).

| # | Problem | Area | Severity | Who can trigger it | Effect | Evidence | Fixed in |
|---|---|---|---|---|---|---|---|
| 1 | Un-metered walk over a shared-subtree library dictionary when checking state limits | VM/executor | Critical | External-message sender (needs a funded uninitialised masterchain account whose address is the message's state hash) | Collation stalls network-wide: depth 30 paused all four nodes for about 45 s; depth 256 produced no masterchain block for 5 min, and no recovery after restart | Demonstrated on a live network; reproduced by a test | tycho-vm: fix(executor): bound public library validation; tycho: test(collator): cover external shared-library admission |
| 2 | The node reads its own stored block parts through a decoder that refuses anything compressed more than tenfold | Storage/sync | Critical | External-message sender (one message gave 16.4×) | Nodes exit at the archive commit, fail storage initialisation on restart, and peers cannot fetch the block | Demonstrated on a live network (11.09× block); reproduced by a test | tycho: fix(core): bound downloads without rejecting valid data |
| 3 | Unbounded decompression of peer downloads | Sync | Critical | A peer serving blocks, archives or states | One response of 8 MiB or less exhausts memory | Confirmed by independent code review | tycho: fix(core): bound downloads without rejecting valid data |
| 4 | Block response not bound to the requested block id | Sync | Critical | A peer serving blocks | Any self-consistent shard block is accepted. Shard proof links carry no signatures | Confirmed by independent code review | tycho: fix(core): bind block responses to the requested id |
| 5 | Builder capacity checks and slice raw reads wrap 16-bit guards | tycho-types | Critical (library soundness) | A library caller passing oversized counts or offsets. No call path from the node | Out-of-bounds or out-of-window reads from the safe API | Reproduced by a test (release-mode reproducers) | tycho-types: fix(cell): prevent overflow in builder capacity checks; fix(cell): enforce slice windows before raw reads |
| 6 | Zero master key authenticates forged master actions | Contracts (Tolk config) | Critical | Anyone, after master-key removal stores zero | Anyone can change any configuration parameter | Reproduced by a test (contract emulator and VM vectors) | tycho: fix(contracts): reject zero master key authorization |
| 7 | Variable-length masterchain destination accepted on send but unroutable | VM/executor | High (reviewer: probably Critical) | Any contract author | All validators exit (`cannot add VarAddr to router statistics` / `addr_var is not supported`), again after restart | Demonstrated on a live network | tycho-vm: fix(executor): reject unrewritable destination addresses; tycho: test(collator): cover invalid masterchain message outputs |
| 8 | An invalid configuration update aborts collation instead of being ignored | Node/config | High | The master-key holder or one passed proposal | Every validator halts deterministically (live: divide-by-zero panic on all four, no recovery). Covers a zero work-unit divisor, malformed param 666, missing params, subsets outside 3..253, `execute_delimiter = 0`, extra-currency overflow and others | Demonstrated on a live network | tycho: fix(config): reject unsafe blockchain configuration at admission; tycho-types: fix(config): validate validator sets before admission |
| 9 | Fee recovery uses pre-burn shard fees, so the fee pool underflows | Collator | High | Governance enabling fee burning, then any transfer | All validators exit (`underlying integer is too large…`), again after restart | Demonstrated on a live network | tycho: fix(collator): recover only unburned shard fees |
| 10 | Ed25519 verification accepts forgeries for small-order keys | Crypto/VM/node | High (latent) | Anyone using a small-order key at a contract or validator trust boundary | Signatures forgeable for such keys | Reproduced by a test (vectors on tycho-crypto 0.4.0 and the VM signature opcode) | tycho-crypto: feat(ed25519): expose strict key authentication; tycho-vm: feat(vm): gate small-order Ed25519 rejection by modifier; tycho: fix(node): reject weak Ed25519 keys at trust boundaries |
| 11 | Masterchain proofs checked against the validator set the block itself names | Sync | High | Holders of more than 2/3 of any stored historical or genesis validator set | An old set can sign an acceptable "next" block, which is persisted | Reproduced by a test | tycho: fix(core): bind masterchain proofs to the key epoch |
| 12 | Points for far-future rounds kept by the broadcast filter without bound | Consensus | High | One validator | Memory and CPU growth on every honest node (≈50–110 GB/day, inferred) | Reproduced by a test (256 entries survive cleanup; component test) | tycho: fix(consensus): bound future broadcasts around known anchors |
| 13 | References to non-existent points hold the shared download limiter | Consensus | High | One validator | An honest node that missed a broadcast stalls; the author is never classified invalid | Reproduced by a test (component level, controlled variant) | tycho: fix(consensus): charge dependency downloads to point authors |
| 14 | 8 MiB reserved per incomplete request after a 4-byte header, with no deadline | Network | High | An unauthenticated outsider with a self-made certificate | Up to 1 GiB per connection retained, multiplied by unbounded identities | Reproduced by a test (32 clients from one address; out-of-memory not driven) | tycho: fix(network): bound incomplete request frames per connection |
| 15 | Persistent queue state declares the wrong chunk count | Storage | High | Arises when about 11 large unprocessed messages are pending at snapshot time | No cold-booting node can read the state until the next persistent state | Reproduced by a test | tycho: fix(core): record the actual persistent queue chunk count |
| 16 | Broadcast rejections from non-signers counted | Consensus | High (liveness) | A consensus peer under the affected round layout | Round progress stalls (multi-node stall inferred) | Confirmed by independent code review | tycho: fix(consensus): ignore non-signer broadcast rejections |
| 17 | Assertion on a validator's own config-changing block in a batch, plus a loop that picks the first master block instead of the last | Collator | High (liveness) | Arises when a validator receives its own consensus-config-changing block in a batch | The node aborts | Reproduced by a test | tycho: fix(collator): resume sessions from the latest batch state |
| 18 | Governance vote replay | Contracts (Tolk and legacy) | High | A governance participant | A signed vote can be counted again | Confirmed by independent code review; contract tests | tycho: fix(config): bind governance proposals to validator rounds |
| 19 | Unsigned stores accept negative values | VM | High | Any contract | Negative amounts or keys become positive; an invalid transfer amount can become real | Reproduced by a test | tycho-vm: fix(vm): reject negative operands in unsigned stores |
| 20 | Contract defects in the Tolk config, elector and slasher (High: config address redirect, PoA whitelist opening, stake above maximum lost, small-order proof of possession, bounced config update, quadratic election gas) | Contracts | High–Low | Various (section 5) | Halt, open admission, lost or frozen stake | Reproduced by a test (contract emulator) | Section 5 |
| 21 | Next block not bound to the requested predecessor | Sync | Medium | A peer with a correctly signed foreign block (equivocation or shared keys) | The node stops in the state applier | Reproduced by a test | tycho: fix(core): require the requested predecessor for next blocks |
| 22 | Cold boot accepts a non-key block as the next key block; a bogus key-block id stalls boot | Sync | Medium | A public overlay peer | Wrong init id persisted, or boot waits forever | Reproduced by a test | tycho: fix(core): require bounded key-block proofs during cold boot |
| 23 | Slow-drip downloads and archive writer sized by compressed bytes | Sync | Medium | A selected peer | A stalled transfer stays pending; memory exceeds the in-memory cap | Reproduced by a test | tycho: fix(core): bound downloads without rejecting valid data |
| 24 | Missing shard contribution treated as an unbounded queue frontier | Collator | Medium (at genesis or hardfork) | A validator processing the affected queue state | Queue bounds wrong | Confirmed by independent code review | tycho: fix(collator): require complete queue frontiers |
| 25 | Queue restore races block garbage collection and panics | Collator | Medium | Arises after early-block garbage collection | The node aborts on restart | Reproduced by a test | tycho: fix(collator): cancel queue restore after block pruning |
| 26 | Crash during a large block garbage-collection pass leaves the node unable to start | Storage | Medium | Crash in a pass removing more than 100,000 blocks (long downtime or catch-up) | Recovery needs a wipe and resync | Reproduced by a test (SIGKILL regression) | tycho: fix(core): make block GC metadata crash safe |
| 27 | Cold boot gives up on the first bad persistent-state part | Sync | Medium | A peer serving an invalid part | Boot fails instead of trying another peer | Reproduced by a test (mock handler) | tycho: fix(core): retry invalid persistent state parts with another peer |
| 28 | Panic when a dependency's validator-set epoch was forgotten | Consensus | Medium | Arises from a stale dependency | The node aborts | Reproduced by a test (component level) | tycho: fix(consensus): handle forgotten dependency epochs without panic |
| 29 | Point uploads paced only by count, not bytes | Consensus | Medium | One validator | 100 × 768 KiB admitted at once (75 MiB) | Reproduced by a test (component level) | tycho: fix(consensus): pace point uploads by response bytes |
| 30 | Cassadilia write-ahead log: partial header or tail after a crash | Storage library | Medium (two findings), Low/Info (two) | Arises from `kill -9`, OOM or power loss, typically during garbage collection | The store refuses to open until manual repair; rarely, silent loss of acknowledged entries | Confirmed by independent code review; repair tests | cassadilia: fix(wal): recover torn tails without losing committed entries |
| 31 | Hardfork tool resets the global balance to the masterchain-only balance | Operator tool | Medium | The operator | Wrong global balance | Reproduced by a test | tycho: fix(cli): preserve global balance in hardfork output |
| 32 | Genesis tool accepts `global_id = 0`, ignores the elector gas envelope and supply, writes key files with umask permissions, and deploys sourceless binaries implicitly | Genesis CLI | Medium | The operator using the defaults | Cross-network signature replay, election stall, key exposure, unaudited code at genesis | Confirmed by independent code review; CLI tests | tycho: fix(cli): require an explicit nonzero genesis global id; fix(cli): guard genesis elector gas envelope; fix(cli): bound genesis election participation by supply; fix(cli): cap genesis supply at 2^100 nanotokens; fix(cli): write secret keys with owner-only permissions; fix(cli): require explicit choices for legacy contract binaries; fix(cli): enable signature-id capability in genesis defaults |
| 33 | VM: padded-integer preload consumes the slice; continuation argument count ignored on execute; dictionary insert errors swallowed | VM | Medium | Any contract using these opcodes | Wrong but deterministic results | Reproduced by a test | tycho-vm: fix(vm): preserve slice when preloading padded integers; fix(vm): honor continuation argument count on execute; fix(vm): propagate dictionary insert errors |
| 34 | Executor: credited value destroyed after a failed bounce; storage cache kept on freeze | Executor | Medium | Any sender / a freezing transaction | Value lost without accounting; overstated storage fees | Reproduced by a test | tycho-vm: fix(executor): retain credited balance after failed bounce; fix(executor): clear storage cache for inactive states |
| 35 | Dictionary lookups and removals disagree on a malformed dictionary | tycho-types | Not separately rated (reachable from VM dictionary opcodes) | Any contract | Inconsistent answers; now exit code 9 | Reproduced by a test | tycho-types: fix(dict): reject labels beyond remaining key bits |
| 36 | Validator signature exchange without a rate limit | Consensus | Low–Medium | One validator | 1,000 invalid signatures checked in 26 ms, repeatedly | Reproduced by a test (component level) | tycho: fix(consensus): rate limit validator signature exchange |
| 37 | Quorum arithmetic duplicated, one copy with the old formula | Node/slasher | Low | — | Overflow unreachable with the shipped elector | Confirmed by independent code review | tycho: fix(weight): use one overflow-safe quorum threshold |
| 38 | Proof signatures not bound to the chain domain | Sync | Low | Only if two networks share more than 2/3 of validator keys | Cross-network proof acceptance | Confirmed by independent code review | tycho: fix(core): bind proof signatures to the chain domain |
| 39 | Value-flow extra currencies decoded out of wire order | tycho-types | Low (latent) | A block producer | Loader mismatch, no hash change | Confirmed by independent code review | tycho-types: fix(types): decode extra currencies in ValueFlow wire order |
| 40 | Extra-currency entry limit off by one | Executor | Low | A contract sending exactly three raw entries | Now fails with code 44 | Reproduced by a test | tycho-vm: fix(executor): enforce raw extra-currency entry limit |
| 41 | Previous-epoch peers stay broadcast receivers; statistics key bounds in wrong byte order; cold-boot discovery dies after peer failures; control status fails after restart | Consensus/collator/sync/control | Low | Various | Liveness and operability | Reproduced by a test | tycho: fix(consensus): refresh broadcast receivers on epoch rotation; fix(collator): compare queue bounds in storage order; fix(core): keep cold-boot discovery alive after peer failures; fix(control): seed account reads from reopened master state |
| 42 | VM: empty stack-range reversal rejected; variable gas charged before validation; zero-width block swap; unknown library mode bits accepted | VM/executor | Low / Info | Any contract | Wrong error class or outcome | Reproduced by a test | tycho-vm: fix(vm): allow reversing an empty stack range; fix(vm): validate stack ranges before variable gas; fix(executor): reject unknown ChangeLibrary mode bits |
| 43 | Shard ancestry false positives; partial masterchain shard ids | tycho-types | Not separately rated (privileged) | A state importer or comparison caller | Wrong shard relations | Reproduced by a test | tycho-types: fix(models): compare the full shard ancestor prefix; fix(models): reject partial masterchain shard IDs |
| 44 | Logical-time overflow; stale queue partitions on restart | Executor/collator | Informational | — | Unreachable on a realistic chain | Confirmed by independent code review | tycho-vm: fix(executor): reject logical-time overflow; tycho: fix(collator): clear every stored queue partition on restart |
| 45 | Transport and HTTP/2 dependency advisories | Dependencies | Denial-of-service class | Any connected peer (quinn); any HTTP/2 client of an exposed RPC (h2) | Resource exhaustion | Confirmed by independent code review | tycho: build(network): update quinn transport lock entries; build(network): update h2 transport lock entry |

**Upstream problems found on the live network after the code freeze.** All three were reproduced on unmodified upstream v1.0.0 and on rc2. Section 7 has the runs; [issues 01–03](issues/) describe them for the maintainers. A consensus *round* is one step of the validators' shared consensus log; the test networks ran about 3.32 rounds per second. `max_total_rounds` is a consensus parameter (part of parameter 29), 1,210 rounds by default, about 6 minutes at that rate. No independent reviewer assigned severities to these three; the ledger gives problem 47 high priority for upstream because restart does not cure it.

| # | Problem | Area | Who can trigger it | Effect | Evidence | State in rc3 |
|---|---|---|---|---|---|---|
| 46 | A validator resumed after a process pause of about 10 s sees a burst of queued broadcasts from its peers, treats it as a flood, and bans those honest peers; the default ban lasts 24 h | Consensus | Only the validator's own environment: a freeze of its process (signal, virtual-machine pause or migration, host suspend, long swap or disk stall). No remote party was involved in the clean runs | Zero to three honest peers banned. With enough bans the paused validator stops producing its own consensus points for the whole ban, while its status and block height look normal. Bans survive a restart | Demonstrated on a live network | Default ban shortened to 2 minutes (tycho: fix(consensus): shorten the default ban for a reached query limit). The cause, the receiver's hard limit on an honest burst, is unchanged. A node configuration file that lists the ban table keeps its own values |
| 47 | A validator-set change that arrives while the previous change's switch is still pending keeps the pending switch round, so the validation session id does not change although the set does | Collator | The master-key holder or a passed proposal writing parameter 34 directly, or causing another set change, shortly after a set change; a launch with an elected period below about 6 minutes; or two set changes soon after a parameter-29 change (inferred). Not an outsider and not a single validator | All validators exit (upstream: `validator session already exists`; rc2: three of four exit with `validation session must change when validation set changes`). On rc2 the same nodes exit again on every restart; restart was not tried on upstream. The network stops for good | Demonstrated on a live network | **Not fixed in code.** The command-line tool refuses direct writes of parameters 32–37 without `--allow-validator-set` (tycho: fix(cli): require an explicit flag for direct validator set writes). Operating rules 16–18 keep a network away from the trigger |
| 48 | A node restarted, or a new node cold-booted, within `max_total_rounds` rounds of the consensus start panics at `consensus/src/dag/dag_round.rs:104` ("1 peers is not enough to run consensus for Round(4)") once its state holds the second validator-set change | Consensus start-up | Only the restarting or joining node, and only inside that window: with ordinary elections it needs an elected period below about 217 s; after a parameter-29 change it needs two set changes within about 1,210 rounds and a restart in those minutes | That node crash-loops until its own local anchor round passes the window (three starts in the test), then joins. The rest of the network is not affected | Demonstrated on a live network | **Not fixed in code.** Operating rules 16 and 18 keep a network outside the window; run validators under a supervisor |

### The most important findings in plain words

**Single-message network halts.** Three separate inputs that need no privilege stopped all four validators of a live test network.

- *The library dictionary.* A crafted library dictionary in one external message made the collator walk the same shared subtree exponentially many times. At full depth, block production stopped and did not resume after restart.
- *The address.* A contract sending to a short variable-length masterchain address produced a message that the node can neither route nor receive. All four validators exited, and exited again on restart.
- *The block.* A block that compresses more than tenfold could be produced by one message. The node then could not read back its own block when archiving it, exited, and could not start again. New nodes could not download that block.

The fixed build skipped the first input and rejected the second with result code 36. It archived, restarted and served the third to a fresh node.

**The configuration-change halt.** In upstream, an invalid configuration value that reaches a block makes collation fail instead of being ignored. The node build aborts on such errors, and every validator computes the same block, so every validator stops at once and again on every restart. The contracts check only that parameters are present, not their values. One master-key message or one passed proposal is enough. The fix adds one admission function that genesis, the collator and node start-up all share. A rejected update keeps the previous configuration, and that block is not a key block. On the live network, three invalid updates were rejected by all four validators while valid ones took effect. The admission predicate covers every fatal configuration use found in a field-by-field sweep. Governance can still set values that are valid but harmful (section 8).

*The side effect of this fix: a frozen configuration.* The admission check accepts or rejects the config contract's whole stored dictionary, and neither the master-key path nor the voted path in the contract checks parameter contents beyond parameters 0, 11 and 20. So a value the nodes reject stays stored, and every later candidate fails with it. On the rc2 live network this was confirmed step by step (section 7): blocks continued and stored block ids matched; a later valid change was stored but never became active; the newly elected validator set never took over, and the old set kept validating 22 minutes past its term; no new election was announced. A master-key repair made the whole stored dictionary active within 3 s. The deadline is the *unfreeze time* of the first set elected after the bad change: that set's start plus the elected period plus the stake holding period (`validators_elected_for + stake_held_for`), after which the elector returns its stakes. Repaired before it, elections resumed by themselves. Repaired after it, the network switched to a set whose stakes had already been returned, and the rc2 elector never announced another election (none in five periods; reinstalling the same elector code changed nothing). Without the master key, a repair by vote is impossible with the default voting thresholds (2 wins for normal parameters, 4 for critical ones), because voting rounds advance only when the active validator set changes, and it cannot change while frozen (confirmed by independent code review, not run).

This is not an upstream defect: upstream halts every validator on the same input. It is the cost of this audit's admission change, which trades a loud network-wide halt for a quiet governance freeze. **What rc3 does:** the command-line tool runs the node's admission rule on "stored dictionary plus this change" before `set-param`, proposal generation and voting, and refuses a change the nodes would reject (`--skip-admission-check` overrides); `tool bc check-config` reports whether the stored dictionary equals the active one and whether nodes accept it, with a non-zero exit code on rejection; and the elector clears a finished election whose stake record was already released, so elections resume after a late repair (reproduced by a test in the contract emulator, including the upgrade from the rc2 elector). **What remains:** the node still freezes on such a value; the tool's check can be overridden or bypassed by any other way of sending the message; two proposals that each pass the check can together produce a rejected dictionary; a voted repair is still impossible while frozen with the default thresholds; after a late repair the nodes may still activate a set whose stakes were already returned, and that set validates with no stake behind it; and an existing network gets the elector change only by an elector code upgrade, which on an already frozen network only the master key can make. [Issue 04](issues/ISSUE-tycho-04-config-values-the-node-cannot-apply.md) raises the trade-off with the maintainers as a design question.

**One-validator consensus attacks.** A single validator could:

- grow every honest node's broadcast filter without bound by sending signed points for far-future rounds;
- tie up the shared download limiter by referring peers to points that do not exist;
- flood signature checks and unpaced uploads.

The fixes:

- bound the filter by the last known anchor plus the configured maximum lag;
- charge downloads to the point's author, so a later referrer can rescue a genuinely missing point;
- rate-limit signature exchange;
- pace uploads by bytes.

The confirmation review found that one hostile validator now cannot halt the network, invalidate honest points, get honest peers banned, or grow memory without bound. What it can still do is in section 8. These fixes are reproduced at component level. On the live rc2 network, a test-only misbehaving validator ran six attack modes for 15 minutes each: honest nodes kept producing and agreeing in every mode, and the two modes that reached sustained pressure showed the fixes' effect against rc1 (section 7).

Sources: `LEDGER.md` section D, entries "D3b step 8" and "D3b finished"; [`SERIES.md`](SERIES.md), [`FOR-MAINTAINERS.md`](FOR-MAINTAINERS.md), [`issues/ISSUE-tycho-01`…`04-*.md`](issues/); [`live-runs/D2-hostile-runs-handoff.md`](live-runs/D2-hostile-runs-handoff.md), [`live-runs/D3-frozen-runtime-handoff.md`](live-runs/D3-frozen-runtime-handoff.md) ("Follow-up (D3b)"); `reviews/D3b-step8-voted-repair.md`, `RX5-rc3-fixes.md`; `gap-check/X1-vm-july-handoff.md`, `X3-executor-leads-handoff.md`, `X5-node-level-leads-handoff.md`, `X7-sync-leads-handoff.md`, `X8-collator-leads-handoff.md`, `Y1-consensus-handoff.md`, `Y2-network-handoff.md`, `Y3-storage-handoff.md`, `T1-types-fixes-handoff.md`; `reviews/RX1-vm-executor-fixes.md`, `R4-sync-proof-admission.md`, `R7-cassadilia-wal.md`, `RW1-config-admission.md`, `F5-confirm-node-core.md`, `H2-blind-consensus.md`, `Z2`/`Z3`/`Z4-final-hunt.md`, `RY1b-consensus-followups.md`.

---

## 5. System contracts

**Conclusion.** v1.0.0's genesis does not deploy the Tolk contracts in its own repository. It embeds legacy 2024 binaries without source in the repository. The owner chose to launch on the in-tree Tolk contracts. They were audited in full, fixed one commit per problem, rebuilt reproducibly, and embedded with a check in CI. No contract path was found by which an outsider, one validator, a one-third coalition or a former validator can steal stake. This holds provided the master key is kept.

**The discovery.** The v1.0.0 genesis tool embeds legacy binaries: a config contract of the TON `config-code.fc` lineage and the elector `contracts/res/old_elector_code.boc`. The repository's `contracts/src/*.tolk` sources were not used. The earlier campaign had swapped the embedded binaries for Tolk builds inside an unrelated weak-key fix, with no independent rebuild. It had also ported the CLI to Tolk in a way that broke voting on a legacy network.

**The owner's decisions:**

- genesis uses the in-tree Tolk config, ordinary elector and slasher, with fixes;
- the network starts with a config master key, which can later be removed by a critical vote;
- validators are chosen by ordinary stake elections, not proof-of-authority;
- there is no on-chain punishment at launch, and the slasher only reports;
- the signature-id capability is enabled from genesis.

**Defects found and fixed in the Tolk contracts** (each with a contract-emulator regression that failed before the fix):

| Defect | Severity | Effect | Fix (tycho commit subject) |
|---|---|---|---|
| Zero master key authenticates forged master actions | Critical | Anyone changes configuration after key removal | fix(contracts): reject zero master key authorization |
| Config parameter 0 can be pointed away from the config account | High | The node rejects the root, and the chain halts | fix(contracts): preserve config account address parameter |
| PoA whitelist opens to everyone when its last address is removed | High | Restricted admission lost | fix(contracts): keep PoA whitelist closed when empty |
| Stake above the maximum silently dropped | High | Funds lost (50,000 tokens in the regression) | fix(contracts): refund stake above configured maximum |
| Proof of possession accepts small-order keys | High | A forgeable key enters the validator set | fix(contracts): reject small-order validator keys |
| Bounced config update leaves the election finished | High | No next election. Stakes frozen until recovery (later clarified: delayed, not lost) | fix(contracts): recover election when config request bounces |
| Election computation quadratic in participants | High (launch blocker) | Out of gas above about 1,000 participants, so rotation stops | Bounded by launch parameters: fix(cli): guard genesis elector gas envelope; test(contracts): pin measured elector gas envelope |
| Config contract confirms validator sets the node refuses (subset outside 3..253) | Medium | The election hangs | fix(config): reject inadmissible masterchain validator subsets |
| Signed vote included the proposal expiry, and anyone could extend a proposal | Medium | Cheap griefing that voids votes in flight | fix(config): keep signed votes valid across proposal extensions |
| Genesis critical list omitted parameters that swap the validator set or mint | Medium | A normal-class vote could change them | fix(cli): mark consensus and mint parameters critical at genesis |
| Null-value removal proposals abort; slasher accepts a zero-key validator | Medium | Governance and slasher errors | fix(contracts): allow removal proposals with null values; fix(contracts): exclude zero-key slasher validators |
| 32-bit signed time key overflows in 2038 | Medium | Election finalisation fails | fix(contracts): sort election timestamps across uint32 range |
| Zero-priced proposals answered with tag zero | Low | Wrong acknowledgement | fix(contracts): acknowledge zero-price proposals |
| (rc3) A finished election whose stake record was already released is never cleared, so no further election is announced | Not rated by the reviewer (governance-triggered) | After a late repair of a rejected configuration, elections stop for good | fix(contracts): resume elections after a finished election's stakes were released |

**The rc3 elector change.** The elector marks an election finished only together with writing its stake record, and it clears the election only when that record still exists and the elected set appears in the active configuration. If the set does not appear before its unfreeze time, the stake record is released and deleted, and the rc2 elector waits for ever. The rc3 elector clears such an election instead (4 lines added, 2 removed). The independent review enumerated every state that reaches the new branch: it needs the elected set to stay absent from the active configuration for longer than the elected period plus the stake holding period, which happens only when nodes reject the stored configuration, when the config address changed, or when governance overwrote the next set. No normal election reaches it, and clearing loses or double-credits no funds, because all stakes of that election were already credited (confirmed by independent code review). While a rejected value stays stored, the rc3 elector repeats elections slowly instead of stopping: each cycle freezes stakes for the elected period plus the holding period and then returns them. Emulator tests reproduce the rc2 stall, then show the clearing, stake recovery, a new election through confirmation, and a code upgrade from the rc2 binary sent from the config address (reproduced by a test, contract emulator). On a live network the rc3 elector cleared the stale election at the elected set's unfreeze time, held a new election in every period while the value stayed rejected, and after the master-key repair the latest elected set became active, the next ordinary rotation followed and all stakes were recovered (demonstrated on a live network; section 7).

Further hardening in the same series:

- parameter 11 is always critical and validated on both write paths;
- external validator voting is removed;
- zero validator keys cannot vote;
- votes are bound to a proposal instance and the validator set;
- costly slasher batches are rejected early;
- the masterchain special gas limit has a floor of 1,000,000;
- weak replacement master keys are rejected;
- failed elections are retried after a parameter change;
- the PoA whitelist survives code upgrades.

A late commit had silently made master-key removal by vote impossible. That contradicted the owner's decision, so removal through a critical proposal was restored and tested (remove, reject, restore).

**Reproducible rebuild and embedding.** Each contract binary was rebuilt from two separate fresh exports of the contract sources (`yarn install --frozen-lockfile && yarn build --all`), and the two builds were byte-identical. The compiler was `@ton/tolk-js` 1.0.0, run with Node v22.18.0 and Yarn 1.22.22. The genesis tool embeds config, elector and slasher. ElectorPoA is built and pinned but not embedded. `scripts/build-contracts.sh --check` rebuilds the sources and compares code roots and bytes against the pinned manifest. CI runs it, and a deliberately corrupted binary makes it fail. The rc3 elector was rebuilt the same way: two fresh exports were byte-identical, and the independent reviewer rebuilt it once more with the same result.

| Contract | Code root (rc3) | Binary SHA-256 (rc3) | Since rc2 |
|---|---|---|---|
| Config | `af09e2e7eae6c9aefdf9a746cebce2916abc1bcc4de7b86d5c319bcd35133588` | `c7865f0b673c0b08979168511c516a26b40801e12380d7a31cb5cc79a7cc73aa` | unchanged |
| Elector | `61a7c5e413a5f2d721b2aba7c25b348ac6540d16ad85bbbe30a0ac3aba8d887f` | `75ffaece7ba33ab65c2440443696d649dbfa6e981d24d96c357233883a0c966e` | changed |
| Slasher | `40ded461b4341365063870246c486bdd33760dc61e96b98478308f7ef8b09369` | `3cb00789b11c75ad9989193037c80ec82575ba3e73c7c2bc02d499c7189c6826` | unchanged |
| ElectorPoA (pinned, not embedded) | `20c4ce8bae04079ced40e5382f0c4d420c9f3a1f36336cd58aafd8ef0967cd92` | `77d6e472efe89d03818ff3b5d7aedd9c5fb6cef4063c57e23409c5fd85dfe1f3` | changed |

The rc1 and rc2 elector (code root `fb49b438…5362`, binary `3ba5f567…6fb4`) is superseded. The embedded elector matters only for a new network's genesis; a running network keeps its elector until a `set-elector-code` action.

The slasher grew from 730 to 746 bytes with an unchanged `slasher.tolk`. This came from a shared library file it imports, and was verified by rebuilding with the earlier library file. Every Rust signer reproduces its contract's signed payload byte for byte and takes the signature id from the network it talks to (confirmed by independent code review). The 78-byte signed vote is identical in the contract, the TypeScript wrapper and the Rust signer.

**Election gas.** On the production Rust executor, a full election at 400 validators with 1,095 dispersed participants used 47,550,512 gas, against a 50,000,000 half-limit (100,000,000 special gas). This is a measured fixture, not a proof of the absolute worst case. The election algorithm itself was not changed. It has the same shape as the TON elector, and a differential test (88 cases) pins its results. The rc3 elector change did not change any pinned gas number, and the differential and gas-envelope tests pass on it.

**Deliberately not changed (inherited behaviour, documented for operators):**

- A stake in an election that never completes cannot be withdrawn until enough stakes arrive or governance changes the parameters. A code repair is the last resort.
- A stake sent with query id 0 gets no confirmation, and the elector keeps 1 token outside stake accounting.
- If the config address or the pending validator set is replaced while an election result awaits confirmation, the election hangs. **Changed in rc3:** the hang now ends once the elected set's stakes are released (the elected period plus the stake holding period), when the rc3 elector clears the election and announces a new one (confirmed by independent code review; the emulator tests for this hang stop before that time, and this route was not run; the same clearing branch ran live through the rejected-configuration route, section 7). A proper cancellation protocol is still backlog, and the operating rule stays.
- A failing election is recomputed on every tick.
- Proposal pre-emption with the critical flag is possible (griefing only).
- A short value cell for parameter −999 makes winning votes abort until the proposal expires (Low).
- There is no on-chain punishment.
- Governance can win at most once per validator set. An election stall, or a frozen configuration (section 4), therefore also freezes governance, and the master key is then the only repair.
- The config contract stores parameter values without checking their contents, apart from parameters 0, 11 and 20. The master-key path can overwrite a parameter but cannot delete it. rc3 adds checks in the command-line tool only (section 4).

Sources: `LEDGER.md` section D (contract entries), entries "D3b finished" and "rc3 tagged"; `STATUS.md` owner decisions; `gap-check/K1-contracts-config-slasher-handoff.md`, `K2-contracts-elector-handoff.md`, `G1-genesis-cli-handoff.md`, `FX1-final-fixes-handoff.md`, `FX4-last-fixes-handoff.md`, `FX5-rc3-fixes-handoff.md`; `reviews/R6-governance-genesis-control.md`, `RK1-config-slasher-contracts.md`, `RK2-elector-contract.md`, `F2-final-genesis-cli.md`, `F3-final-contracts.md`, `F4-confirm-contracts-cli.md`, `D3b-step8-voted-repair.md`, `RX5-rc3-fixes.md`; `RELEASE-rc3.md`.

---

## 6. Dependencies and toolchain

**Conclusion.** The audited release keeps upstream v1.0.0's dependency graph and adds only targeted, semver-compatible updates. The dependency advisory scan went from 40 vulnerabilities and 24 warnings (upstream) to 22 and 11. Two remaining advisories are reachable, and both only through optional or operator-controlled paths that the operating rules close.

- **Compiler.** Rust 1.99.1 is pinned in the node's `rust-toolchain.toml`. The reason is a compiler fix for an x86-64 FFI `bool` return-value miscompilation, relevant to a C callback in a dependency. Reachability from Tycho is unproved, but a compiler fix applies to the release artifact regardless. Raising the minimum supported Rust version for upstream is not needed.
- **Policy.** The dependency set is upstream's, plus:
  - quinn-proto 0.11.19 and quinn-udp 0.5.16 (peer-reachable denial of service);
  - h2 0.4.16 (HTTP/2 denial of service on an exposed RPC);
  - cassadilia 0.4.8 with the audit's patches, instead of the 0.4.7 that v1.0.0 locks;
  - five lock-only updates made after triage: rustls 0.23.46 (with rustls-webpki 0.103.17), zstd-safe 7.4.0 (zstd-sys 2.2.0), webpki-roots 1.0.10, tokio 1.53.3, chacha20 0.10.2.
- **Why not cassadilia 0.5.0.** It rewrites the database settings from format v4 to v5 with no rollback.

| Scan (`cargo audit`) | Vulnerabilities | Warnings |
|---|---:|---:|
| Upstream v1.0.0 | 40 | 24 |
| Release candidate 1 | 31 | 23 |
| Release candidates 2 and 3 (same `Cargo.lock`) | 22 | 11 |

rc3 changed no manifest or lock file, so its dependency set is rc2's. The rc3 manifest records no separate scan.

**What remains, and why.** All 54 entries on rc1 were triaged one by one.

| Remaining item | Reachable? | Why it stays |
|---|---|---|
| quick-xml 0.39.2 (two advisories) | Yes, but only with the optional S3 feature: a hostile or compromised configured S3 endpoint can cause excessive CPU or memory use | The fix (0.41) is outside object_store's compatible range. Operating rule: trusted S3 endpoint only |
| hickory-proto 0.25.2, record-count allocation (RUSTSEC-2026-0491) | Yes, in the CLI's public-IP probe: a hostile DNS answer causes about 18 MB of allocation per small response | The fix is in 0.26. Operating rule: pass the public address explicitly |
| hickory-proto DNSSEC and zone-text advisories | No: DNSSEC is disabled and no zone text is parsed | Fix outside the compatible range |
| scc 2.4.0 | No: keys cannot panic on comparison | The fix needs a major version |
| lru, memmap2, rand, rustix, url, crossbeam-epoch, libz-sys | No: the affected API or feature is unused | — |
| bincode, chrono, humantime, paste, pin-utils (unmaintained) | No specific exploit | Upkeep risk |

Fresh lock audits of the four libraries found no further vulnerabilities. tycho-types has one extra unmaintained warning, from a benchmark dependency.

Sources: `gap-check/A1-advisories-handoff.md`; `reviews/R8-dependencies-tls-toolchain.md`; `STATUS.md` decision 1 and checklist item 3; `RELEASE-rc2.md`, `RELEASE-rc3.md`.

---

## 7. Runtime evidence

**Conclusion.** On live four-validator networks, the audited build ran normal operation identically to upstream and survived all five network-halting inputs that stopped upstream. The frozen rc2 build then passed its own certification for normal operation, a 60-minute soak, the hostile inputs, large state, message deduplication and all six misbehaving-validator modes. The certification failed in four places, traced to three upstream problems and one side effect of this audit's configuration admission. Each led to an rc3 change or an operating rule. The shortened rerun of rc3 then passed in all five parts.

### Normal operation (upstream v1.0.0 and the audited line after the first review round)

| Step | Outcome |
|---|---|
| Upstream bring-up | Four nodes agreed for 181 s: masterchain 26 → 77 |
| Audited bring-up | Four nodes agreed for 180 s: masterchain 7 → 57. Node, RPC and metrics ports bound to loopback only |
| Restart | Clean stop of one validator for 60 s: caught up within 30 s of restart. `kill -9` for 60 s: caught up within 30 s |
| Transfers | Masterchain and base-workchain transfers. All four nodes returned identical final balances |
| Elections | Two validator-set rotations through the contracts on each build: key blocks 35 and 125 on upstream, 35 and 86 on the audited line. All four advanced after both |
| Fresh joiner | A fifth non-validator node with an empty database synced after rotation 1 and stayed matched through rotation 2 (`is_synced=true`) |

### Hostile inputs (upstream v1.0.0 against the audited line after the second review round)

| Scenario | Upstream | Audited |
|---|---|---|
| Shared-library dictionary | Depth 30: all four held for about 45 s. Depth 256: no masterchain block for 301 s; after restart, control endpoints failed throughout and no new block appeared | Neither message produced a transaction. Masterchain advanced 111 → 196 in 303 s; responsive after restart; 239 common block ids matched |
| Variable-length masterchain destination (from shard and from masterchain) | All four exited (`cannot add VarAddr to router statistics` / `addr_var is not supported`) and repeated after restart | The send action failed with code 36. The network advanced, and all common block ids matched |
| Highly compressible block (11.09×) | At the archive switch, nodes exited with `Suspicious compression ratio detected`. All four failed storage initialisation after restart | The archive committed on all four. Restart was fine. A fresh fifth node downloaded the archive and matched at masterchain 178 |
| Fee burning | Fine at 1/2. At full burn, all four exited (`underlying integer is too large to fit in target type`) and repeated after restart | Continued; value-flow, fee-pool and global-balance equations all held |
| Invalid configuration | Zero work-unit divisor: divide-by-zero panic on all four, no recovery | Three invalid updates (zero divisor, duplicate validator key, two-member subset) were rejected by all four without a key block. Valid updates took effect. All 439 stored masterchain ids matched |

Block ids matched across nodes in every audited run.

### Live certification of the frozen rc2 build

Release binary SHA-256 `25562000…93b7`, fresh four-validator networks with 180-second elections unless stated otherwise, all ports on loopback. Elapsed time about 10.5 hours. Results are demonstrated on a live network unless stated otherwise.

| Part | Result | Key numbers |
|---|---|---|
| A — bring-up, restarts, transfers, two rotations, joiner | **FAIL** | Rotations at key blocks 35 and 86; a fresh non-validator joiner synced; all four agreed on transfer balances; a separate `kill -9` restart caught up within 30 s. A validator cleanly restarted after the second rotation panicked at start-up (problem 48); the other three continued |
| B — governance through the real contracts | **FAIL**, then explained | A validator-voted proposal (parameter 40) passed in two voting rounds and took effect; a critical master-key-removal proposal expired with no votes; a valid master-key change took effect. 91 of 92 invalid candidates were rejected by all four nodes with the active configuration unchanged and blocks continuing; one (parameter 0) could not be delivered to admission. In a same-chain sequence, a valid change after a rejected one did not take effect (the configuration freeze, section 4) |
| C — the five hostile inputs | PASS | Shared-library depth 30 and 256, both destination variants, the 11×-compressible block with a fresh fifth node, full fee burn, and the 91 invalid configurations. Blocks advanced throughout, all restarts were clean, and every common stored block id matched (up to 971 per run) |
| D — catch-up, suspension, garbage collection, cold boot, soak | **FAIL** on item 4 | Catch-up across a session-changing key block in about 5 s (validator and non-validator); `SIGSTOP` of 30, 120 and 360 s caught up in 10.3–11.1 s; restart after block garbage collection matched in about 5 s. A cold-booting fifth node after two rotations, with the first bootstrap peer down, panicked (problem 48). Soak: 60 minutes, 60/60 transfers, masterchain 6 → 1,021 on all four, 1,065 common stored block ids with no mismatch, memory 118–123 MiB at start and 167–171 MiB at the end |
| E — large state and message deduplication | PASS | An account with 64,020 cells under 100 cheap updates: shard collation 1.5 → 64.7 ms mean. 179 unique external messages with duplicates re-sent: exactly one transaction per message hash, also across 30/120/360 s suspensions |
| F — one misbehaving validator, rc2 against rc1 | PASS for liveness in all six modes; **FAIL** in the lag runs | Below. The lag runs found the paused-validator ban (problem 46) |

**Misbehaving-validator comparison.** A separate test-only binary played one misbehaving validator against three honest validators, 15 minutes per mode, once with honest rc2 nodes and once with honest rc1 nodes (before the final-hunt fixes).

| Mode | rc2 | rc1 | What it shows |
|---|---|---|---|
| Far-future points | Memory +32,604 KiB mean, levelled after start-up | +645,128 KiB, about 42 MiB per minute | 19.8 times less growth; the broadcast-filter bound works |
| Block-signature flood | 1,021 invalid signatures reached verification on the three honest nodes; 5.4 % of one core | 13,802; 6.1 % | 13.5 times fewer checks. Drops before verification and saturation of the 64-per-second limit were not measured |
| Download flood | 82.4 million queries, no stall | 64.7 million, no stall | Liveness only: every payload was 0 bytes, so the byte caps were not exercised |
| Forged includes, forged witness, withholding | Test node banned after its first burst | The same | Ban-and-continue only; sustained pressure, and so the fixes' effect, was not reached |

Limits: the test binary cannot isolate one honest peer's traffic, force a gap between the consensus head and the top-known anchor, create 768 KiB points, or build a changing-validator-set topology, and per-peer outbound bytes were not measured, so the 2 MiB/s upload cap is unmeasured. Short positive memory slopes in some modes do not prove that memory stays flat indefinitely.

**Operational observations** (not failures): the report-only slasher logs `failed to commit blocks batch: not initialized` once every 100 masterchain blocks; nodes 2–4 log `failed to preload archive … mc_seqno=1` at start-up; and the harness's height-only health check reported PASS for a validator that had left consensus, so monitoring must watch own consensus points (rule 22).

### Follow-up analysis of the four failures

| Failure | Control on upstream v1.0.0 | What the follow-up showed | Led to |
|---|---|---|---|
| Start-up panic (problem 48) | Reproduced on the first attempt | Inside the window: two panics, then the third start joined, because what matters is the node's own local anchor round. Outside the window six restart types passed (three clean stops, `kill -9`, all four at once for 30 s, a cold fifth node with the first bootstrap peer down), each catching up in 3–12 s with no block-id mismatch. Needs an elected period below about 217 s | Rules 14, 16 and 18; `upstream/ISSUE-tycho-02` |
| Permanent halt at a third quick validator-set change (problem 47, new) | Reproduced: all four exited | With 180-second elections the third set change came before the second's switch round; rc2 lost three of four nodes and they exited again on restart. With 420-second elections the restarts above all passed | Validator-set write guard in the command-line tool; rules 16–18; `upstream/ISSUE-tycho-01` |
| Configuration freeze (section 4) | Not applicable: upstream halts instead | All four predictions of the contract reading were confirmed live: blocks continue, the old set validates past its term (22 minutes observed), an early repair activates everything within 3 s and elections resume, and a late repair leaves the rc2 elector without elections (none in five periods). Recovery by a new elector code was not tried live | Tool pre-check, `check-config`, guard, elector recovery; rules 19–21 and 25; `upstream/ISSUE-tycho-04` |
| Paused-validator ban (problem 46) | Reproduced: one of three runs banned two honest peers for 24 h | No misbehaving node is needed. Pauses of 2 and 5 s banned nobody; pauses of 10 and 20 s banned between zero and three honest peers, varying from run to run. With three peers banned the validator produced no own point for the whole ban while its block height kept up. Restart restores the bans; `node mempool unban` per honest peer restored own points in 1.9 s. With a 2-minute ban set in the node configuration the validator rejoined 0.8 s after expiry, and a download-flooding node on the same network stayed limited (17.8 million soft rejections in 12 minutes, memory flat between 131 and 160 MiB, blocks continuing). Two of four validators paused together for 10 s: blocks paused only during the freeze, no bans | Default ban of 2 minutes; rules 22–24; `upstream/ISSUE-tycho-03` |

The rc2 certification therefore stands as a FAIL on Parts A, B, D and F as run. Under the stop rule none of the four failures blocks release by itself, because none can be triggered by an outsider or another single validator; rc3 contains the changes listed in section 1.

### Shortened live rerun of rc3

The full certification was not repeated. The rerun ran on 2026-11-28 on four validators with the release binary built from the rc3 tag (SHA-256 `12fe232e3a5074f50b44e6243bef4d2ec81b5704dbfa6e14f37a1d742473cbf3`; the server's source tree was compared with the tag file by file), one network at a time, with a 420-second elected period wherever elections ran. **All five parts passed** (demonstrated on a live network).

| Part | Result | Deciding observations |
|---|---|---|
| 1. Normal path | PASS | Two rotations (key blocks 35 and 154). A master-key change of parameter 14 passed the tool's pre-check and became active at key block 38. 20 of 20 transfers delivered, with the same balances on all four nodes. 168 common stored block ids, no mismatch. The live elector's code root is `61a7c5e4…887f`, the rc3 value |
| 2. Paused validator, default settings | PASS | The generated node configuration lists no ban table, so the built-in default applies. The first 10-second pause made the validator ban two of its three peers. Each ban lasted 2 minutes and the journal shows the ban and its removal. During the ban the validator produced a point in every second round; 15 ms after the removal it was back at full rate, with no operator action |
| 3. Tool checks | PASS | Refused: a malformed parameter 1 through `set-param`, direct writes of parameters 34 and 35, proposal generation for the malformed value, and the vote for a proposal that had been generated with the override. The config contract's sequence number stayed 0. `check-config` reported the stored configuration as accepted |
| 4. Stored-but-rejected value, late repair | PASS | With the override the malformed value was stored; all four nodes rejected it and `check-config` exited 1. The rc3 elector cleared the finished election at the elected set's unfreeze time, 14 minutes before the repair, and announced a new one at once. The master-key repair, sent without the override, produced a key block 3 s later; the latest elected set became active, the old set's stakes were released and recovered, and the next ordinary election and rotation followed. In rc2 the same sequence left the elector's active set id at 0 and no election for 35 minutes |
| 5. Soak | PASS | 20 minutes on the repaired network: 80 of 80 transfers, three more rotations each followed by stake recovery, the same four processes throughout, no panic, no ban, 927 common stored block ids with no mismatch |

Three observations from part 4 matter to an operator. First, while the value stays rejected the rc3 elector does not wait: it holds one election per period (three before the repair), returns each elected set's stake at its unfreeze time although that set never validated, and the old set keeps validating with its own stake frozen. Second, while the stored configuration is rejected the tool refuses every other change without the override; only the repair itself passes the pre-check. Third, the repair activates whatever set is stored at that moment. In this run it was the latest elected set and its stake was still frozen.

Limits: one pause only, because the first one produced the ban; the elector code root was read from the live elector account, not decoded from the zerostate file; the repair landed while the latest elected set's stake was still frozen, and the other case, a repair between a set's stake release and the end of the next election (about 2 of every 10 minutes at the test parameters), in which the activated set validates without stake until the next rotation, was not run; four validators on one host over loopback.

Sources: [`live-runs/D1-localnet-handoff.md`](live-runs/D1-localnet-handoff.md), [`live-runs/d1/`](live-runs/d1); [`live-runs/D2-hostile-runs-handoff.md`](live-runs/D2-hostile-runs-handoff.md), `runs/d2/`; `tasks/D3-frozen-runtime.md`, [`live-runs/D3-frozen-runtime-handoff.md`](live-runs/D3-frozen-runtime-handoff.md) (including "Follow-up (D3b)"), `runs/d3/*-RESULT.md` (notably [`live-runs/d3/D5-soak-RESULT.md`](live-runs/d3/D5-soak-RESULT.md), `F-*-comparison-RESULT.md`, `F-lag*-RESULT.md`, `D3b-*-RESULT.md`); `reviews/D3b-step8-voted-repair.md`; `LEDGER.md` entries from "D3 Part F lag run" to "rc3 live rerun passed"; `tasks/D4-rc3-rerun.md`, [`live-runs/d3/RC3-rerun-RESULT.md`](live-runs/d3/RC3-rerun-RESULT.md), `runs/d3/RC3-evidence/`.

---

## 8. Residual risks

**Conclusion.** None of the known residuals lets an outsider or a single validator halt the network, according to the confirmation reviews. The largest open exposures are:

- outsider memory pressure through unbounded connections;
- harmful but admissible parameters set by governance;
- the election gas bound, which the economics must hold;
- two upstream defects that are not fixed in code and are kept away only by launch parameters and governance discipline: the halt on quick validator-set changes and the start-up panic;
- the configuration freeze, which rc3 makes harder to reach and easier to recover from but does not remove.

| Risk | Who can exploit it | Cost to them | What it does | Mitigation | Evidence |
|---|---|---|---|---|---|
| Unbounded connection count | An outsider with self-made certificates | Bandwidth about 1:1 with the memory held | Each incomplete request holds body memory up to the bytes actually sent within the 30 s deadline (at most 8 MiB per request). There is no application-wide byte or connection cap, and each handler task holds about 8 KiB | None in code. A correct admission design (validator exemption, per-prefix counts, eviction, QUIC Retry, queued dials) is backlog. Raw QUIC Initial floods were not load-tested | Confirmed by independent code review |
| One hostile validator, after the fixes | One validator | Its own bandwidth | Pins about 170 MB of broadcast cache and up to 62 of 250 download slots per honest node; takes 2 MiB/s of upload and 64 signature checks/s per honest node. In a narrow double-miss case it delays a missing point by about 10–20 s (inferred). Far-future reports limited to one per author per 24 h | Accepted residual. On the live rc2 network honest nodes stayed live in all six attack modes (section 7); the byte caps and the 2 MiB/s figure were not measured live | Confirmed by independent code review; component tests; liveness demonstrated on a live network |
| Four colluding validators | Four or more validators (13 or more in the set) | Collusion | Can again fill the shared download slots (4 × 62 ≥ 250) | Outside the single-validator scope; backlog | Confirmed by independent code review |
| Governance sets a harmful parameter beyond the admission checks | The master-key holder or a critical vote | Privileged | Examples: writes of parameters 32–38 not checked by the contract (node admission catches malformed ones; since rc3 the command-line tool refuses direct writes of 32–37 without a flag, but 38 is not guarded); a large `electedFor` (parameter 15) can make critical votes unwinnable; the elector gas envelope (parameters 16 and 20) is checked only at genesis; `electionsEndBefore ≤ 60` stalls elections; setting the master key to a key nobody holds is accepted | Operating rules: rehearse every change on a test network; cold custody of the master key | Confirmed by independent code review |
| Election stall above the participant bound | Anyone able to stake about 1,096 × `min_stake` | That much stake, locked | Every election tick runs out of gas. Rotation stops, the old set keeps validating, and stakes stay locked. Each block re-runs a 100M-gas tick (block-time impact not measured) | `min_stake ≥ ceil(S_max / 1095)`; monitor participants and issuance; master-key repair | Reproduced by a test (gas measured on the emulator and the real executor) |
| Stakes locked in an election that never completes | Arises from an election stall | — | Registered stakes cannot be withdrawn until a successful election or a repair | Fund enough validators; governance parameter change; code repair as a last resort | Confirmed by independent code review |
| Pending-election governance race | Governance | Privileged | Replacing the config address or the next validator set during confirmation hangs elections; with the rc3 elector the hang ends after the elected period plus the stake holding period | Operating rule; backlog protocol change | Reproduced by a test (contract emulator) for the hang; the rc3 ending confirmed by independent code review |
| Halt on quick validator-set changes (problem 47) | The master-key holder or a passed proposal; or the launch configuration | Privileged | Two set changes closer than `max_total_rounds` rounds stop every validator for good; restart does not cure it on the audited build | **Not fixed in code.** Elected period of hours; no direct validator-set writes (refused by the tool without a flag); no set change soon after a parameter-29 change (rules 16–18). No recovery other than restart was tried | Demonstrated on a live network |
| Start-up panic near the consensus start (problem 48) | The node's own restart or cold boot inside the window | — | That node crash-loops until its local anchor passes the window | **Not fixed in code.** Rules 14, 16 and 18 | Demonstrated on a live network |
| Paused-validator ban (problem 46) | The validator's own host (process freeze) | — | With the rc3 default, about 2 minutes without own consensus points after a pause of about 10 s, during which its status and height look healthy. A real broadcast flooder is now banned for 2 minutes at a time and re-banned on its next excess query, instead of for a day | Default 2-minute ban; monitoring of own points; `node mempool unban` (rules 22–24). The receiver's hard limit on an honest burst is unchanged | Demonstrated on a live network (with the 2-minute ban set in configuration); the rc3 default reproduced by a test |
| Configuration freeze after rc3 | The master-key holder or a passed proposal storing a value the nodes reject | Privileged | Later configuration changes, validator rotation and elections freeze until repair; a voted repair is impossible while frozen with default thresholds; a late repair can leave a set validating with no stake | Tool pre-check and `check-config`, which can be overridden or bypassed and cannot see two proposals that are each valid but together rejected; rc3 elector recovery (new networks, or after an elector upgrade); master key kept; rules 19–21 and 25 | Demonstrated on a live network (rc2); rc3 changes reproduced by tests |
| Governance liveness with few genesis validators | One offline validator | None | With four or fewer equal-weight validators, normal proposals need unanimity | Launch with at least 13 validators; keep the master key | Confirmed by independent code review |
| Cold boot with a single slow honest peer | Network conditions | — | The node may exit after about 11 s of attempts. Only the last bad peer is avoided | Run nodes under a supervisor that restarts them (upstream was worse) | Confirmed by independent code review |
| Storage power loss not tested | Hardware or power failure | — | Behaviour under real power loss (ext4 ordered and writeback, XFS), disk-full, and upgrade from 0.4.7 with garbage collection and `kill -9` is unverified | Backlog; real-hardware tests | Not exercised |
| Remaining dependency advisories | A hostile S3 endpoint; a hostile DNS answer | — | CPU or memory exhaustion of that process | Trusted S3 only; explicit public address | Confirmed by independent code review |
| tycho-types soundness issues not reachable from the node | A library caller | — | The tree returned by `get_subdict`, `CellParts` invariants and ABI items remain open | Upstream library work | Confirmed by independent code review (no node caller) |
| Deep cell trees in privileged imports | The operator (snapshot or zerostate import) | — | Recursive walks abort above about 8,591 levels. Ordinary transactions are capped at 512 | Use trusted state files | Reproduced by a test |
| Long-range limit of cold boot | Holders of old validator keys | — | Cold boot has an inherent long-range trust limit | Trusted bootstrap sources | Confirmed by independent code review |
| Proposal storage growth | Funded proposers | Proposal fees | There is no cap on the number of proposals | Price parameter 11 realistically and monitor | Confirmed by independent code review |
| Control socket and key handling | Local users | Local access | Socket permissions follow the umask; no key zeroisation | Operating rule | Confirmed by independent code review |
| Not exercised so far | — | — | Full chain application across a validator-set change from real archives (only a synthetic test); a hostile archive-path test for the predecessor check; the public SSE suspicion; elections with 400 validators and about 1,095 participants on the real collator; elections with 13 or more live validators; slasher batches from every validator; the misbehaving-validator experiments the test binary cannot express (section 7); the `Sequential` session-numbering mode for problem 47; recovery of an existing network by an elector code upgrade; a late configuration repair that lands between a set's stake release and the end of the next election (section 7) | The pre-launch rehearsal; rule 20 for the late repair | Not exercised |

Sources: `reviews/RY1b-consensus-followups.md` (residual risk), `RX5-rc3-fixes.md` (N1, N2, N5, N8), `D3b-step8-voted-repair.md`; [`issues/ISSUE-tycho-01`…`04-*.md`](issues/); [`live-runs/D3-frozen-runtime-handoff.md`](live-runs/D3-frozen-runtime-handoff.md) ("Follow-up (D3b)"); `RY2-network-fix.md`, `RY23b-network-storage-followups.md`, `RX7-sync-proof-fixes.md`, `RC1-cassadilia-rework.md`, `F3-final-contracts.md`, `F4-confirm-contracts-cli.md`, `F6-confirm-libraries.md`; `gap-check/Y2-network-handoff.md`, `K2-contracts-elector-handoff.md`, `X4-deep-cells-handoff.md`, `A1-advisories-handoff.md`; `LEDGER.md` section D.

---

## 9. Operating rules and launch parameters

### Operating rules for the network operator

1. **Build from the rc3 tags with Rust 1.99.1.** Run `scripts/build-contracts.sh --check` on that commit and confirm the contract hashes in section 5 (the elector hash is new in rc3).
2. **Give every network its own non-zero `global_id` and its own master key.** Keep parameter 19 equal to the `global_id`. Keep the signature-id capability enabled. Decide the signature-domain capability on purpose. Never change parameter 19.
3. **Keep the config master key permanently, in cold custody.** Never set it to a key you do not hold. It is the only repair when elections stop or the configuration freezes, and it can also replace the elector code, so it controls all stakes. **Do not remove it while the config contract can store values that the nodes reject**, which is the case for the shipped contract: with the default voting thresholds a frozen configuration cannot be repaired by vote.
4. **Check the actual state after every master action.** Its sequence number advances even when the action fails.
5. **Rehearse every configuration change and every contract upgrade on a test network first**, ideally on a copy of current chain state, and see rule 19 for what to check after it executes. Upgrade the elector with arguments when its storage layout changes.
6. **Never lower `special_gas_limit`.** Never raise `max_validators` above 400 without new gas measurements. Keep the masterchain subset within 3..253 and `min_validators` at 3 or more.
7. **Keep `maximum supply / min_stake ≤ 1,095` over the network's whole life.** Block rewards erode this bound. Raise `min_stake` by governance as supply grows.
8. **Do not replace parameter 0, 34 or 36 while an election is waiting for its validator set to be confirmed.** Parameter 0 cannot be changed at all.
9. **Stake with a non-zero query id** (the CLI does this). If a vote bounces with code 34, re-read the proposal and sign again.
10. **Monitor:**
    - "config candidate rejected" and `rejecting config contract update` node logs, and a non-zero exit of `tool bc check-config`;
    - an election marked finished without a following rotation, and a validator set still active past its `utime_until`;
    - elector tick exit −14 and the `failed` flag;
    - repeated extensions of one proposal;
    - the actual participant count and election gas;
    - each validator's own consensus points and last anchor round (rule 22).
11. **Use only a trusted S3 endpoint** if the optional S3 feature is enabled. **Pass each node's public address explicitly** instead of letting the CLI probe it.
12. **Keep key files at 0600 and the control socket private.** Pass secrets through stdin or a protected file, not on the command line.
13. **Decide explicitly whether any sourceless legacy binary is deployed** (minter, EverWallet, multisigs, giver). The default genesis deploys none. If parameter 2 is set, its minter is a deliberate choice.
14. **Run validators under a supervisor that restarts them.** A node that crash-loops at start-up inside the window of problem 48 gets out by itself after a few starts.
15. **Before launch, run the exact zerostate on a private network**: one governance proposal through acceptance with node admission, one full election and rotation, and stake recovery through a real wallet.

Rules added after the live certification:

16. **Set an elected period measured in hours** (parameter 15, `validators_elected_for`). Two validator-set changes closer than `max_total_rounds` consensus rounds (about 6 minutes on the test network) halt every validator for good (problem 47), and with an elected period below about 217 s a restarting node panics (problem 48). With 180-second elections the test network halted 7.5 minutes after genesis without any fault. Measure your network's round rate during the rehearsal.
17. **Never write parameters 32–37 directly**, by master key or by proposal. Validator sets come from the elector. Since rc3 the command-line tool refuses `set-param`, proposal generation and voting for these parameters unless `--allow-validator-set` is given. That flag only switches this refusal off; it does not make the write safe, and a direct write near another set change is the trigger of problem 47. Parameters 31 and 38 are outside the guard. Do not use `--skip-admission-check` either: it skips the check of rule 19.
18. **Do not change the validator set shortly after a parameter-29 change.** A parameter-29 change restarts the consensus window, so two set changes within about `max_total_rounds` rounds after it would halt the network, and a restart in those minutes would panic. Schedule parameter-29 changes well away from the next election's switch, and rehearse them.
19. **For every configuration change:** let the tool's pre-check run (default since rc3); rehearse it on a test network with the same stored state; after it executes, run `tool bc check-config` and confirm a new key block and the new active value with `tool bc get-param --rpc`. `get-param --rpc` shows the active configuration; `check-config` compares it with what the contract stores. The check after execution is needed because two proposals that each pass the pre-check can together produce a rejected dictionary.
20. **A rejected stored value is an incident with a deadline.** On any `rejecting config contract update` line or a failing `check-config`, rewrite the bad parameter at once with the master key (`tool bc set-param [--raw-value] N <last active value>`); that also activates the valid changes stuck behind it. The deadline is the unfreeze time of the first validator set elected after the bad change (`elect get-state`, `past_elections`), which is that set's start plus `validators_elected_for` plus `stake_held_for`. Before it, everything resumes within seconds (demonstrated on a live network). After it, the rc2 elector never holds another election (demonstrated). The rc3 elector clears the stale election at that time and holds a new election in every period while the value stays rejected, returning each set's stake at its unfreeze time (demonstrated on a live network). A late repair activates the set stored at that moment. In the live run this was the latest elected set with its stake still frozen, and rotation and stake recovery went on normally. If the repair lands between that set's stake release and the end of the next election, the activated set validates with no stake behind it until the next rotation (confirmed by independent code review, not run live). Before a late repair, check with `elect get-state` that the stored set still has a `past_elections` entry, or wait until the next election has finished.
21. **Repairs by vote and by master key have traps.** A repair proposal must be generated with `--ignore-prev-value` while stored and active values differ, or it is refused at creation or silently not executed. The master-key path overwrites a parameter but cannot delete it; for an optional parameter whose correct state is absence, plan a voted removal or a code upgrade. While the configuration is frozen, a voted repair cannot pass with the default thresholds (rule 3).
22. **Monitor each validator by its own consensus points and last anchor round** (`produced point` log lines, metric `tycho_mempool_last_anchor_round`) and by its ban journal (`node mempool dump-bans`), not by block height. A validator that has left consensus still shows a healthy status and the right block height.
23. **Check the ban table in every existing node configuration file.** A file that lists `mempool.bans` (for example one written by `tycho init config --all` from rc2 or earlier, or a custom table) keeps its own values and does not get the rc3 default. Set `mempool.bans.query_limit_reached.duration` to `"2m"` there. The table must list every event tag, each duration must be longer than one minute, and the journal lifetime must cover the longest ban. Avoid process pauses on validator hosts (virtual-machine pause or migration, suspend, heavy swapping).
24. **Recover a validator that banned honest peers** without restarting it (a restart restores the bans from the journal): run `tycho node mempool dump-bans --control-socket <sock>`, then `tycho node mempool unban --peer-id <id> --control-socket <sock>` for each honest validator listed, then confirm new `produced point` lines and an anchor round equal to the peers'. In the test, own points returned 1.9 s after the unban and nothing was needed on the peers.
25. **An existing network gets the rc3 elector change only by an elector code upgrade** (`tool bc set-elector-code` with the rc3 elector, rehearsed first). Make it while validator rotation still works: on an already frozen network a voted upgrade cannot pass with the default thresholds, and only the master key can make it.

### Launch-parameter sheet

| Parameter | Constraint found by the audit | Where enforced |
|---|---|---|
| Network id (`global_id`, parameter 19) | Non-zero and unique per network. It is the signature replay domain | Genesis tool refuses zero or missing. Rule: never change parameter 19 |
| Master key custody | A strong, non-small-order Ed25519 key, held in cold custody, never replaced by an unheld key, and not removed while the contract can store values the nodes reject | Genesis template demands an operator-supplied strong key; the contract rejects weak replacement keys. Custody and keeping it are rules |
| Elected period (parameter 15, `validators_elected_for`) | Hours, never minutes. At the test network's round rate, below about 6 minutes the network halts and below about 217 s early restarts panic | Rule (not checked by the genesis tool or by admission) |
| Validator-set parameters (32–37) | Never written directly; set only by the elector | The tool refuses direct writes without `--allow-validator-set`. Otherwise a rule |
| Consensus parameters (parameter 29) | No validator-set change within about `max_total_rounds` rounds after a change | Rule |
| Ban for a reached query limit (node configuration `mempool.bans.query_limit_reached`) | 2 minutes. Files that list the ban table keep their own value | rc3 default; existing files: rule |
| Elector code | The rc3 elector (`61a7c5e4…887f`) | Embedded for new networks; an existing network needs `set-elector-code` |
| Validator count cap (`max_validators`, parameter 16) | At most 400 at 100,000,000 special gas | Genesis tool refuses more. Later changes: rule (not in node admission) |
| Participant bound against minimum stake and supply | `min_stake ≥ ceil(S_max / 1095)` (smallest units), where `S_max` is the maximum supply that can ever reach stakers. The default 10,000-token minimum holds only if `S_max ≤ 10,950,000` tokens. Genesis supply is at most 2^100 nanotokens | Genesis tool checks the initial supply and caps it. Later issuance: rule |
| Special gas limit (parameter 20) | 100,000,000; never lower | The contract refuses below 1,000,000. Otherwise a rule |
| Minimum validators at launch (parameters 16 and 17) | At least 13 validators for the first election, each with `min_stake` or more, together at least `min_total_stake` (100,000 tokens at template values). A genesis set of five or more is preferable: four or fewer need unanimity | Rule |
| Critical-parameter list (parameter 10) | 0, 1, 2, 3, 5, 7, 8–12, 14–25, 28, 29, 31–38, 43, 50, 666. Parameter 11 is also intrinsically critical in the contract and is in parameter 9 | Genesis tool default. Removal from the list needs a critical vote |
| Signature id | `CapSignatureWithId` enabled in genesis. Every signer takes the id from the network | Genesis default; the control signer refuses a mismatched network. Rule: keep it enabled |
| Legacy binaries | Not deployed unless explicitly chosen; output lists every deployed code root. Code overrides need an explicit "unaudited" choice | Genesis tool |
| S3 endpoint and public-IP probe | Remaining reachable advisories | Rule: trusted S3 only; explicit public address |
| Proposal prices and voting setup (parameter 11) | Prices affordable for real proposals, including extension cost. Storage time at least the rotations needed to win | The contract checks feasibility. Prices: rule |
| Configuration changes | Every change rehearsed on a test network first, checked with `tool bc check-config` after it executes, and its activation confirmed by a key block | Rule (stop rule); node admission rejects the known fatal values; since rc3 the tool pre-checks each change |

Sources: `gap-check/FX1-final-fixes-handoff.md` (operating rules), `G1-genesis-cli-handoff.md` (launch parameters), `K2-contracts-elector-handoff.md` (participant bound), [`live-runs/D3-frozen-runtime-handoff.md`](live-runs/D3-frozen-runtime-handoff.md) ("Follow-up (D3b)": recovery procedures, ban configuration), `FX5-rc3-fixes-handoff.md`; `reviews/F2-final-genesis-cli.md` (operator checklist), `F3-final-contracts.md` and `F4-confirm-contracts-cli.md` (operating rules, critical list), `D3b-step8-voted-repair.md` (section 6), `RX5-rc3-fixes.md` (N1, N2, N5); [`live-runs/d3/D3b-B-step7-RESULT.md`](live-runs/d3/D3b-B-step7-RESULT.md), [`live-runs/d3/D3b-F-step11-RESULT.md`](live-runs/d3/D3b-F-step11-RESULT.md), [`live-runs/d3/D3b-F-step12-13-RESULT.md`](live-runs/d3/D3b-F-step12-13-RESULT.md), [`live-runs/d3/D3b-R-restart-RESULT.md`](live-runs/d3/D3b-R-restart-RESULT.md); `gap-check/A1-advisories-handoff.md`.

---

## 10. For the upstream maintainers

> Publication note: this section describes the state on 2026-11-28, before publication. The series is now published as branch `audit-fixes` of each fork; the pull-request drafts are in [commits/](commits/), the issue drafts in [issues/](issues/), and [FOR-MAINTAINERS.md](FOR-MAINTAINERS.md) has the current state.

**Conclusion.** Every fix in rc3 is available as a per-problem commit series on a local `upstream/audit-fixes` branch in each repository. Each commit covers one problem (problem, impact, fix, test) with audit ids removed, and has a pull-request draft under `v2/upstream/`. Four issue drafts describe the live-network problems: two have no fix in the series (the halt on quick validator-set changes and the start-up panic), and two are only reduced by it (the paused-validator ban and the configuration freeze). Nothing has been pushed, opened or filed. By the owner's decision, pull requests open only once the full audit is finished.

| Repository | Upstream base | Commits | Scope |
|---|---|---:|---|
| `tycho-crypto` | `460c08e` | 1 | Strict Ed25519 authentication |
| `tycho-types` | `a73951a0` | 8 | Config and wire-model validation, cell and dictionary soundness |
| `tycho-vm` | `2fdfd29f` | 14 | VM and executor behaviour |
| `cassadilia` | v0.4.8 | 2 | WAL recovery and inherited locks |
| `tycho` | `0212f725` | 106 (rc2 had 101) | Node, consensus, network, storage, contracts, CLI, lock updates |

**Issue drafts** (not filed; [`FOR-MAINTAINERS.md`](FOR-MAINTAINERS.md) lists them):

| Draft | Problem | Request to the maintainers |
|---|---|---|
| [`issues/ISSUE-tycho-01-vset-change-during-pending-switch.md`](issues/ISSUE-tycho-01-vset-change-during-pending-switch.md) | Problem 47: permanent halt when a set change arrives before the pending switch round | Choose the layer that owns the invariant: let the session registry and slasher accept a replaced set that never became active, change the session id on every set change, or defer the second change |
| [`issues/ISSUE-tycho-02-startup-panic-after-two-vset-changes.md`](issues/ISSUE-tycho-02-startup-panic-after-two-vset-changes.md) | Problem 48: start-up panic near the consensus start | Do not build rounds the peer schedule cannot describe, align the start-up guard with the real bottom, or return a retryable error instead of panicking |
| [`issues/ISSUE-tycho-03-paused-validator-bans-honest-peers.md`](issues/ISSUE-tycho-03-paused-validator-bans-honest-peers.md) | Problem 46: paused validator bans honest peers | Do not ban on a single over-limit burst, suspend hard limits briefly after a detected local stall, shorten the default ban, and expose active bans |
| [`issues/ISSUE-tycho-04-config-values-the-node-cannot-apply.md`](issues/ISSUE-tycho-04-config-values-the-node-cannot-apply.md) | Design note: v1.0.0 halts on an unusable stored value; whole-dictionary admission freezes governance instead | Is halting or freezing the intended failure mode; should the contract validate values, or admission work per parameter |

**Order.**

1. Open the libraries first: tycho-crypto, then tycho-types, then tycho-vm. Cassadilia is independent and goes before the node.
2. Open the node pull requests in [`SERIES.md`](SERIES.md) order, once the required library fixes are available. There are three explicit cross-repository dependencies:
   - strict key admission in the node needs strict key authentication (crypto) and validator-set admission (types);
   - the shared-library regression test needs the VM's public-library validation;
   - the invalid-destination regression test needs the VM's destination rejection.
3. Open the five lock-only dependency pull requests last.

**Tree equality.** A branch `audited/v1.0.0-rc3-series` in each repository adds the local workspace wiring commit to the series. Its tree equals the frozen rc3 tag; the orchestrator checked this independently, with identical tree ids in all five repositories (node tree `069cefc3…d222`). For the four libraries the rc3 series is the rc2 series, because the libraries did not change. The rc3 changes were placed where a maintainer expects them: the three tool commits right after configuration admission, the elector fix before the single commit that embeds the contract binaries (so the elector binary is introduced once), the ban default with the consensus commits, and the test repair folded into the commit that introduced the test. At the node series tip, 95/95 per-commit build checks of the changed or new commits, 641 tests, lint, format, 72 contract tests and the contract binary check pass (`gap-check/S1-upstream-series-handoff.md`, section "rc3"). The orchestrator also checked that all 106 rows of [`SERIES.md`](SERIES.md) and all 106 pull-request drafts name the commits of the final history in order. The wiring commit (`build(local): audited workspace wiring`) is not upstream material. The rc1 and rc2 series branches are kept.

**Caveats.**

- **Cassadilia.** The series is based on 0.4.8, the line that node v1.0.0 uses. A trial cherry-pick onto upstream 0.5.0 conflicts in `src/wal/manager.rs`, so that pull request needs a deliberate rebase.
- **Coordinated upgrades on an existing network.** Several changes are consensus-visible. They are fine for a new network started on this code, but an existing network needs a coordinated upgrade:
  - VM and executor semantic corrections;
  - dictionary opcodes on a malformed dictionary now exit with code 9;
  - the extra-currency limit now fails sends with exactly three raw entries (code 44);
  - queue-frontier completeness changes block content while a shard has no contribution;
  - configuration admission;
  - the switch to the Tolk system contracts and the new signed vote payload.
- **Library keys.** Before activating the library-key rule on an existing network, scan live masterchain state for mismatched library keys.
- **Consensus dependency downloads.** The fix is three source commits squashed into one upstream commit. Never cherry-pick part of it; one part alone is a panic and a hang.
- **Network framing.** The pull request must not mention the admission caps and global budget that were tried and removed.
- **Test hygiene.** Plain `cargo test -p tycho-core --lib` dies with SIGSEGV or SIGABRT on pure upstream v1.0.0 too. Tests that expect a panic share a process with a global hook that exits. `cargo nextest`, which upstream's own `just test` uses, is clean.
- **Runtime evidence.** The pull-request drafts of the rc3 commits and the issue drafts cite the rc3 live rerun (section 7). `contracts/BUILD.md` names the elector source commit of the audited line, not of the series; the draft of the binary commit says so.
- **Issue drafts before filing.** Drafts 01, 03 and 04 now describe the final rc3 state (guard for parameters 32–37, the commits by subject, the rerun results). Draft 01 is the most important one for the maintainers: the series has no fix for it.

Sources: [`FOR-MAINTAINERS.md`](FOR-MAINTAINERS.md), [`SERIES.md`](SERIES.md), [`commits/`](commits/), [`issues/ISSUE-tycho-01`…`04-*.md`](issues/); `gap-check/S1-upstream-series-handoff.md`; `LEDGER.md` section D and entry "rc3 tagged"; `RELEASE-rc3.md`.

---

## 11. Post-launch backlog

**Network and consensus**

- Correct connection-admission design. It needs:
  - production high-priority affinity for validators;
  - reconnection immunity;
  - eviction instead of refusal;
  - per-prefix accounting;
  - QUIC Retry before accepting unvalidated addresses;
  - measured limits, including a QUIC Initial-flood load test.
- Download limiter against four or more colluding validators, and the double-miss download case.
- The broadcast limiter after a local pause (problem 46): do not ban on a single over-limit burst, or suspend hard limits for a short grace period after a detected local stall; a metric for active bans and a start-up log line listing bans restored from the journal. Neither design has been evaluated against a real flooder.
- The collator's session handling for a set change during a pending switch (problem 47) and the start-up path near the consensus start (problem 48), following the options in the issue drafts. Upstream decision; not changed in rc3.
- The misbehaving-validator experiments the test binary could not express: isolating one honest peer's traffic, a head–anchor gap, 768 KiB points, a forgotten-epoch link at a set change, and per-peer outbound bytes.

**Elections and governance**

- Election protocol: cancellation or confirmation for pending results, so the config-address and validator-set race can be fixed.
- An optional on-chain participant cap, or a staged election computation.
- Skip recomputing a failing election until its parameters change.
- Contract-side checks for master or critical writes of parameters 32–38.
- Configuration admission design (upstream design question, `ISSUE-tycho-04`): validation in the config contract of what can be checked there (decodability, ranges, divisors), or admission per parameter instead of for the whole dictionary. Either would shrink the configuration freeze.
- A node metric and alert for "stored configuration differs from active".
- Command-line tool notes from the rc3 review: `check-config` reports "rejected" and exits non-zero when the stored dictionary equals the active one but the active one fails the current rule, although nodes reject nothing then (it should report "unchanged"); negative parameter indices other than −999, −1000 and −1001 are refused with a misleading message by `set-param` and proposal generation and not checked at all for votes; parameter 38 is outside the validator-set guard.
- After a late repair the nodes can activate a validator set whose stakes were already returned, which then validates with no stake behind it (present before and after rc3).
- Elector gas envelope in node admission for parameter 16/20 changes (a consensus change; owner decision).
- Slashing as a separately audited upgrade (the slasher is report-only at launch).
- PoA genesis builder, if PoA is ever chosen.

**Storage**

- Real-hardware power-loss emulation (ext4 ordered and writeback, XFS), a disk-full run, and an upgrade from cassadilia 0.4.7 with garbage collection and `kill -9`.
- Cold-boot robustness:
  - an avoid-set of bad peers;
  - waiting for neighbours instead of spending attempts;
  - not penalising peers for local errors.
- Persist applied mempool epochs locally, if short validator epochs are wanted.

**Libraries and dependencies**

- tycho-types: the tree returned by `get_subdict`, `CellParts` invariants, ABI items; recursion hardening for privileged state imports.
- Dependency upgrades that need incompatible versions: quick-xml through object_store, hickory-proto 0.26, scc 3.

**Upstream packaging**

- Remaining should-fix items: split the control revert from the download-bounds commit, and rename the contract-manifest test.

---

## 12. Appendix: evidence index

All paths are relative to the audit's working archive, which is not part of this publication. Files that are included in this repository are linked.

| Topic | Files |
|---|---|
| Authoritative ledger of units and decisions | `LEDGER.md` (section D supersedes tables A and B) |
| Architecture and owner decisions, stop rule, certification checklist | `STATUS.md`, `REVIEW_PROTOCOL.md`, `FINAL_REVIEW_NOTES.md` |
| Frozen manifests | `RELEASE-rc1.md`, `RELEASE-rc2.md`, `RELEASE-rc3.md` |
| Review of the earlier campaign's units | `reviews/R1-consensus-vset.md` … `reviews/R8-dependencies-tls-toolchain.md` |
| VM and executor | `gap-check/X1-vm-july-handoff.md`, `X3-executor-leads-handoff.md`, `X4-deep-cells-handoff.md`, `X5-node-level-leads-handoff.md`; `reviews/RX1-vm-executor-fixes.md`, `RX3-executor-fixes-round2.md` |
| Decompression and downloads | `gap-check/X6-decompression-bounds-handoff.md`; `reviews/RX6-decompression-bounds.md` |
| Sync, proofs, cold boot | `gap-check/X7-sync-leads-handoff.md`; `reviews/RX7-sync-proof-fixes.md` |
| Collator and fees | `gap-check/X8-collator-leads-handoff.md`; `reviews/RX8-collator-fee-fixes.md` |
| Configuration admission and key strictness | `gap-check/W1-config-admission-handoff.md`; `reviews/RW1-config-admission.md` |
| tycho-types | `gap-check/X2-types-july-handoff.md`, `T1-types-fixes-handoff.md`; `reviews/RT1-types-fixes.md` |
| Cassadilia | `gap-check/C1-cassadilia-wal-handoff.md`, `C3-cassadilia-stress-*.tsv`; `reviews/R7-cassadilia-wal.md`, `RC1-cassadilia-rework.md` |
| System contracts | `gap-check/K1-contracts-config-slasher-handoff.md`, `K2-contracts-elector-handoff.md`; `reviews/RK1-config-slasher-contracts.md`, `RK2-elector-contract.md`, `F3-final-contracts.md`, `F4-confirm-contracts-cli.md` |
| Genesis, CLI, embedded binaries | `gap-check/G1-genesis-cli-handoff.md`, `FX1-final-fixes-handoff.md`; `reviews/F2-final-genesis-cli.md` |
| Integration and final fixes | `gap-check/I1-integration-handoff.md`, `I2-integration-handoff.md`, `FX2-final-fixes-handoff.md`, `FX3-i4-handoff.md`, `FX4-last-fixes-handoff.md`, `L1-rc2-lint-handoff.md`; `reviews/F1-final-node-core.md`, `F5-confirm-node-core.md`, `F6-confirm-libraries.md` |
| Final blind hunt | `reviews/Z1`–`Z5-final-hunt.md`, `H1-blind-transaction-path.md`, `H2-blind-consensus.md` |
| Consensus, network, storage fixes from the hunt | `gap-check/Y1-consensus-handoff.md`, `Y2-network-handoff.md`, `Y3-storage-handoff.md`; `reviews/RY1-consensus-fixes.md`, `RY1b-consensus-followups.md`, `RY2-network-fix.md`, `RY3-storage-fixes.md`, `RY23b-network-storage-followups.md` |
| Dependency advisories | `gap-check/A1-advisories-handoff.md` |
| Runtime evidence before rc2 | [`live-runs/D1-localnet-handoff.md`](live-runs/D1-localnet-handoff.md), [`live-runs/d1/`](live-runs/d1); [`live-runs/D2-hostile-runs-handoff.md`](live-runs/D2-hostile-runs-handoff.md), `runs/d2/` |
| Live certification of rc2 | `tasks/D3-frozen-runtime.md`, [`live-runs/D3-frozen-runtime-handoff.md`](live-runs/D3-frozen-runtime-handoff.md); `runs/d3/A-*`, `B-*`, `C-*`, `D1-*` to `D4-*`, `E*-RESULT.md`; soak [`live-runs/d3/D5-soak-RESULT.md`](live-runs/d3/D5-soak-RESULT.md); misbehaving validator `runs/d3/F-*-comparison-RESULT.md`, `F-rc2-*-RESULT.md`; lag runs [`live-runs/d3/F-lag-consensus-RESULT.md`](live-runs/d3/F-lag-consensus-RESULT.md), [`live-runs/d3/F-lag120-RESULT.md`](live-runs/d3/F-lag120-RESULT.md), [`live-runs/d3/F-lag1800-RESULT.md`](live-runs/d3/F-lag1800-RESULT.md); compact evidence `runs/d3/*-evidence/` |
| Follow-up analysis of the rc2 failures | `tasks/D3b-restart-after-rotations.md`; "Follow-up (D3b)" in [`live-runs/D3-frozen-runtime-handoff.md`](live-runs/D3-frozen-runtime-handoff.md); [`live-runs/d3/D3b-R-restart-RESULT.md`](live-runs/d3/D3b-R-restart-RESULT.md), [`live-runs/d3/D3b-B-step7-RESULT.md`](live-runs/d3/D3b-B-step7-RESULT.md), [`live-runs/d3/D3b-F-step9-RESULT.md`](live-runs/d3/D3b-F-step9-RESULT.md), [`live-runs/d3/D3b-F-step10-RESULT.md`](live-runs/d3/D3b-F-step10-RESULT.md), [`live-runs/d3/D3b-F-step11-RESULT.md`](live-runs/d3/D3b-F-step11-RESULT.md), [`live-runs/d3/D3b-F-step12-13-RESULT.md`](live-runs/d3/D3b-F-step12-13-RESULT.md); `reviews/D3b-step8-voted-repair.md`; `LEDGER.md` entries "D3 Part F lag run" to "D3b finished" |
| rc3 changes and review | `tasks/FX5-rc3-fixes.md`, `FX5b-rc3-finish.md`, `FX6-queue-test-hang.md`; `gap-check/FX5-rc3-fixes-handoff.md` (with "Follow-up (FX5b)"), `FX6-queue-test-hang-handoff.md`; `reviews/RX5-rc3-fixes.md`; `LEDGER.md` entries "FX5 written" and "rc3 tagged" |
| rc3 rerun | `tasks/D4-rc3-rerun.md`; result [`live-runs/d3/RC3-rerun-RESULT.md`](live-runs/d3/RC3-rerun-RESULT.md); evidence `runs/d3/RC3-evidence/` |
| Upstream series and issues | [`FOR-MAINTAINERS.md`](FOR-MAINTAINERS.md), [`SERIES.md`](SERIES.md), [`commits/`](commits/), [`issues/ISSUE-tycho-01`…`04-*.md`](issues/); `gap-check/S1-upstream-series-handoff.md` |

---

## Record inconsistencies

1. **VM finding labels.** [`SERIES.md`](SERIES.md) labels the padded-integer preload fix "VM-H3", the continuation-argument fix "VM-H2", and the empty-range reversal fix "VM-H6". The VM handoff and its independent review label them C2, C3 and H4; their H2 and H3 are the bounce-accounting and freeze-cache fixes. This report uses the handoff and review labels and severities.
2. **Contract code roots in the operator checklist.** `reviews/F2-final-genesis-cli.md` (checklist item 2) and `gap-check/G1-genesis-cli-handoff.md` give config, elector and slasher code roots (`048c8244…`, `014c0ad3…`, `9f97dc4c…`) that the later rebuilds superseded. `FX1-final-fixes-handoff.md` gives a config binary hash (`37b6d47c…`) that the final rebuild also superseded. The elector root and hash in `FX4-last-fixes-handoff.md`, `RELEASE-rc1.md` and `RELEASE-rc2.md` (`fb49b438…`, `3ba5f567…`) are in turn superseded by rc3. This report uses the values in `RELEASE-rc3.md`. Operators must not confirm genesis against any older root.
3. **Signed vote length.** The genesis handoff describes an 82-byte signed vote domain. The later fix removed the expiry from the signed bytes, giving the 78 bytes stated in the confirmation review. This report uses 78.
4. **Dependency commit ids.** The dependency handoff and the rc2 manifest list the five lock commits under different working-history ids, because they were rebased during rc2 assembly. In the published series the five commits are [`ee6e9758d2`](https://github.com/jouliene/tycho/commit/ee6e9758d287e01fc2341a56fd0eef6e1ccea7e8) … [`058a31570b`](https://github.com/jouliene/tycho/commit/058a31570b151b5845541c4145e18503fa32657d).
5. **tokio.** Ledger table A records tokio 1.53.3 as dropped. Section D and the rc2 manifest include it, for a different advisory (RUSTSEC-2026-0386). The later record is used.
6. **Status file.** `STATUS.md` now names rc2 as the tracked release candidate and records that the owner was told about the exclusion of the dependency sweep and answered "continue", explicitly "not as an explicit owner ruling"; so the records still hold no explicit owner confirmation of the exclusion. Its checklist header still says the items "are tracked against rc2", and its runtime item ends at the rc3 decision, before the rc3 tag. `RELEASE-rc3.md` and the ledger entry "rc3 tagged" supersede it.
7. **The "80% done" claim.** The audit brief refers to the earlier campaign's "80% done" claim. No such figure appears in the records under `v2/`, so section 3 states only the recorded unit outcomes.
8. **Range of the validator-set guard.** The ledger's rc3 decision (entry "D3b finished") and the issue drafts `ISSUE-tycho-01` and `ISSUE-tycho-04` name parameters 32, 34 and 36. The review recommended `32..=38`. The final rc3 guard covers 32–37 and leaves 31 and 38 outside (`FX5-rc3-fixes-handoff.md` "Follow-up (FX5b)", ledger entry "rc3 tagged"); `RELEASE-rc3.md` describes the review's recommendation as "extended to parameters 33, 35, 37". This report uses 32–37.
9. **Stale state in the upstream drafts (resolved).** Before the rc3 rerun, `ISSUE-tycho-04` and [`FOR-MAINTAINERS.md`](FOR-MAINTAINERS.md) described the rc3 changes and the runtime certification as pending. Both were updated after the rerun and the rc3 series (ledger entries "rc3 live rerun passed" and "rc3 series verified; audit closed").
10. **Timing of the hard limit in the short-ban run.** For run `d3b-f-rc2-shortban-a1`, `ISSUE-tycho-03` says the hard limits came "within 0.1 s of resume", while [`live-runs/d3/D3b-F-step12-13-RESULT.md`](live-runs/d3/D3b-F-step12-13-RESULT.md) and the runtime handoff give 0.3–0.4 s after the node's first log line after the pause. This report states no figure for that run.

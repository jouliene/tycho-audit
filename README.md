# Tycho v1.0.0 security audit

This repository holds the report of a security audit of the
[Tycho](https://github.com/broxus/tycho) blockchain node v1.0.0 and of the
libraries it uses: tycho-types 0.3.6, tycho-vm 0.3.7 (with its transaction
executor), tycho-crypto 0.4.0 and the cassadilia blob store. The node's
command-line tools and its Tolk system contracts (config, elector, slasher)
were in scope. The fixed code is in five forks; this repository indexes it.

**Who ran it.** The audit was run by the owner of this repository, using AI
agents of two model families (OpenAI Codex sessions and Anthropic Claude
agents) that wrote and reviewed each other's work: fixes written on one side
were reviewed blind by the other, and no agent certified its own work
([REPORT.md, section 2](REPORT.md#2-how-the-audit-was-run)). It is **not** an
audit by a third-party security firm. It started from an earlier campaign by
another AI system and re-checked each unit of that campaign
([section 3](REPORT.md#3-what-happened-to-the-previous-campaigns-work)).

**What is published and what is not.** The report cites the audit's working
archive (ledger, status file, task briefs, session handoffs, reviews, raw run
evidence). That archive is not part of this publication; only the run
results and three run handoffs are included, under [live-runs/](live-runs/).
Commit ids that the report does not link belong to the audit's unpublished
working history. The published history is the per-problem series indexed in
[SERIES.md](SERIES.md). Hostile input generators and the misbehaving test
node used in the live runs are not published.

## Verdict

From [REPORT.md, section 1](REPORT.md#1-summary):

- Upstream v1.0.0 is not fit to launch a production network. One ordinary
  user, one peer or one validator can stop every validator or exhaust nodes.
  Five halting defects were shown stopping a four-validator test network;
  three of them need no privilege, two need a governance action.
- The audited release is **ready for launch on two conditions**: the launch
  parameters in section 9 are set, and the operating rules in section 9 are
  followed.
- Two upstream problems are **not fixed in code** and are kept away only by
  operating rules: a permanent halt when the validator set changes twice
  within about `max_total_rounds` consensus rounds, and a start-up panic of
  a node restarted near the consensus start. Two more are only reduced: a
  briefly paused validator banning honest peers, and a configuration freeze
  that is a side effect of this audit's own configuration admission.
- Defects that need the master key or a passed governance vote were not all
  closed; they became operating rules and backlog.

## Get the code

The release is tag `audited-v1.0.0` (branch `audited`) of the node fork. It
pins the four library forks by git revision, so a plain clone builds:

```sh
git clone --branch audited-v1.0.0 https://github.com/jouliene/tycho
cd tycho
cargo build --release -p tycho-cli --locked     # Rust 1.99.1, pinned by rust-toolchain.toml
sha256sum Cargo.lock target/release/tycho
scripts/build-contracts.sh --check              # needs Node.js, Yarn 1, jq and xxd; see contracts/BUILD.md
```

System prerequisites are those of upstream Tycho. The expected hashes, the
library revisions and the verification commands are in
[RELEASE.md](RELEASE.md).

## What changed

| Repository | Fork | Commits over the upstream base |
|---|---|---:|
| tycho (node) | [jouliene/tycho](https://github.com/jouliene/tycho) | 106 |
| tycho-types | [jouliene/tycho-types](https://github.com/jouliene/tycho-types) | 8 |
| tycho-vm | [jouliene/tycho-vm](https://github.com/jouliene/tycho-vm) | 14 |
| tycho-crypto | [jouliene/tycho-crypto](https://github.com/jouliene/tycho-crypto) | 1 |
| cassadilia | [jouliene/cassadilia](https://github.com/jouliene/cassadilia) | 2 |

Each commit fixes one problem or updates one dependency family and has its
own description and test. [SERIES.md](SERIES.md) lists every commit with its
problem, severity and who can trigger it; the full descriptions are in
[commits/](commits/).

## What an operator must know

Read [section 9 of the report](REPORT.md#9-operating-rules-and-launch-parameters):
the operating rules and the
[launch-parameter sheet](REPORT.md#launch-parameter-sheet). Among them: an
elected period of hours, never minutes; never write validator-set parameters
32–37 directly; keep the master key in cold custody for the life of the
network; treat a rejected configuration as an incident with a deadline;
monitor each validator's own consensus points, not only block height.
Residual risks are in [section 8](REPORT.md#8-residual-risks).

## For upstream maintainers

[FOR-MAINTAINERS.md](FOR-MAINTAINERS.md) explains how the series is
organised, the order and dependencies, and the caveats for an existing
network. Tracking issue: https://github.com/broxus/tycho/issues/1128. The four problems found on the
live networks are described in [issues/](issues/).

## Method and limits

- Each claim in the report carries an evidence level: demonstrated on a live
  network, reproduced by a test, confirmed by independent code review, or
  inferred. Many findings rest on code review or component tests only.
- Live evidence comes from private four-validator test networks on one host
  over loopback, upstream and audited builds side by side. No public or
  production network was used. The full live certification ran on the
  previous release candidate; the final one had a shortened rerun.
- Not exercised, among others: 13 or more live validators, elections at 400
  validators on the real collator, real power loss, raw QUIC Initial floods,
  upgrade of an existing network (report sections 7 and 8).
- The published tree at tag `audited-v1.0.0` was itself built and tested
  (node suite, release build from a fresh clone, library suites, contract
  tests and rebuild check). The live runs used the internal tree, which
  differs from it only in the library wiring and one line of
  `contracts/BUILD.md` ([RELEASE.md](RELEASE.md)).

**No warranty.** The report and the code are provided as is. The audit does
not show that the code is free of defects.

## Licence

The documents in this repository are licensed under
[CC BY 4.0](LICENSE). The code in the forks keeps the upstream licence
(MIT or Apache-2.0).

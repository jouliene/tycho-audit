# For upstream maintainers

Tracking issue in `broxus/tycho`: https://github.com/broxus/tycho/issues/1128.

Nothing here is expected of you. Each pull request can be merged, taken in
part (in order), cherry-picked or closed. The report is in
[REPORT.md](REPORT.md); section 10 is written for you.

## How the series is organised

Each fork has a branch `audit-fixes` on the upstream release base. Each
commit covers one problem or one dependency family and carries, in its
message, the problem, the impact, the fix and the test. Audit-internal ids
are not in the messages. The same text, with links to the live-run evidence
where there is any, is in [commits/](commits/). [SERIES.md](SERIES.md) lists
the order, severity and trigger.

| Repository | Upstream base | Commits | Main scope | Pull request or issue |
|---|---|---:|---|---|
| `tycho-crypto` | `460c08e` (0.4.0) | 1 | Strict Ed25519 authentication | https://github.com/broxus/tycho-crypto/pull/1 |
| `tycho-types` | `a73951a0` (0.3.6) | 8 | Config and wire-model validation, cell and dictionary soundness | https://github.com/broxus/tycho-types/pull/68 |
| `tycho-vm` | `2fdfd29f` (0.3.7) | 14 | VM and executor behaviour | https://github.com/broxus/tycho-vm/pull/28 |
| `cassadilia` | tag `v0.4.8` | 2 | WAL recovery and inherited locks | https://github.com/broxus/cassadilia/issues/10 |
| `tycho` | `0212f725` (v1.0.0) | 106 | Node, consensus, network, storage, contracts, CLI, lock updates | https://github.com/broxus/tycho/pull/1129 |

Branch `audited` of each fork adds at most one commit,
`build: pin the audited libraries by git revision`, to the series. It is the
tree that was built and tested and is not meant for upstream
([RELEASE.md](RELEASE.md)).

## Order and dependencies

1. Libraries first: tycho-crypto, then tycho-types, then tycho-vm. Types
   uses the strict key API from crypto for validator-set admission; the VM
   depends on both. Cassadilia is independent of the others.
2. The node series in [SERIES.md](SERIES.md) order, once the library fixes
   are available. The node manifests and `Cargo.lock` in the series still
   name the released library versions, so the branch does not compile
   against the released crates; the version requirements and the lock need
   reconciling with whatever library releases you publish. Until then, a
   reviewer can build it with the `[patch.crates-io]` lines given in the node
   pull request.
3. The explicit cross-repository behaviour dependencies are:
   - [`06d6616d9c`](https://github.com/jouliene/tycho/commit/06d6616d9cdcad1be2085c156c15f3411be9bba0) (strict key admission in the node) needs tycho-crypto
     [`2065336e1f`](https://github.com/jouliene/tycho-crypto/commit/2065336e1f897592d614ce418ea0e652a3400e10) (strict key authentication) and tycho-types
     [`7771741793`](https://github.com/jouliene/tycho-types/commit/777174179319fad6b088dd4a911ca684b6e10a59) (validator-set admission);
   - [`d7dc2b5445`](https://github.com/jouliene/tycho/commit/d7dc2b5445905b9c6b9c0100abca7b6e8fb178fc) (shared-library admission regression test) needs
     tycho-vm [`32f107a28e`](https://github.com/jouliene/tycho-vm/commit/32f107a28ebb63f0257ef4b0a174424b8747b836) (public-library validation);
   - [`37ad7f30ca`](https://github.com/jouliene/tycho/commit/37ad7f30ca2d2ae4e021db61b2da176adb3b5c57) (invalid-destination regression test) needs tycho-vm
     [`dae09cd082`](https://github.com/jouliene/tycho-vm/commit/dae09cd08277bd33c8f3a56356d2ef5d07dc559c) (unrewritable destination rejection).

   All node build and integration checks used the complete library series.
4. The five lock-only dependency-family commits come last
   ([`ee6e9758d2`](https://github.com/jouliene/tycho/commit/ee6e9758d287e01fc2341a56fd0eef6e1ccea7e8) … [`058a31570b`](https://github.com/jouliene/tycho/commit/058a31570b151b5845541c4145e18503fa32657d)). They carry no application source
   edits and are distinct from the two earlier lock updates
   ([`cb40be097e`](https://github.com/jouliene/tycho/commit/cb40be097e4c1978af4438e7dd99823f948cf0b4), [`07d0883175`](https://github.com/jouliene/tycho/commit/07d0883175770d4ef059a9d8ce19926734b890a9)).

The rc3 changes sit where a reader expects them: the three command-line
safety and diagnostic commits right after node configuration admission
([`418e8d5a4b`](https://github.com/jouliene/tycho/commit/418e8d5a4b7d717aa112e990e2718ace54d650ab)–[`ac97a2e31d`](https://github.com/jouliene/tycho/commit/ac97a2e31d896ddb4e497c75e99c5ed49efcd969)), the elector source fix
([`ddfc918e14`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8)) right before the single commit that embeds the contract
binaries ([`9188af4a36`](https://github.com/jouliene/tycho/commit/9188af4a36f67839df238bac99be37a1bbe131e3)), and the ban default ([`77b23aadd1`](https://github.com/jouliene/tycho/commit/77b23aadd10c45f910449d6e1eaa05428fb98fcb)) with the
other consensus commits.

## Most severe problems

| Problem | Who can trigger it | Effect | Fix commit |
|---|---|---|---|
| Shared-subtree public library validation | External-message sender | Network-wide progress can stop on a bounded input | tycho-vm [`32f107a28e`](https://github.com/jouliene/tycho-vm/commit/32f107a28ebb63f0257ef4b0a174424b8747b836) |
| Unbounded or inconsistent peer downloads | Block or archive serving peer | Memory exhaustion, failed archive persistence, or failed catch-up | tycho [`f6bdd75eec`](https://github.com/jouliene/tycho/commit/f6bdd75eec1ab322837b496102c9273e7f31fa94) |
| Unbound block response | Block-serving peer | Wrong block or proof accepted for a requested id | tycho [`45e9bfcb47`](https://github.com/jouliene/tycho/commit/45e9bfcb47d3f652dc7e6fa4471e19446e22fbfe) |
| Invalid masterchain destination address | Contract author | Validators exit while processing its message | tycho-vm [`dae09cd082`](https://github.com/jouliene/tycho-vm/commit/dae09cd08277bd33c8f3a56356d2ef5d07dc559c) |
| Full fee-burn recovery underflow | Governance config plus ordinary transfer | Validators exit and repeat the failure after restart | tycho [`9fde753676`](https://github.com/jouliene/tycho/commit/9fde75367630c34574df37ed540a07f0ecbe1535) |
| Unsafe blockchain configuration | Governance proposer or genesis operator | Validated blocks can trigger panics or divergent behaviour | tycho [`159ddb56e7`](https://github.com/jouliene/tycho/commit/159ddb56e755b4a7b0365e80f45f5368e06ee579) |
| Far-future broadcast cache growth | One validator | Unbounded per-peer memory growth; too narrow a bound harms catch-up | tycho [`8b9b5fcd54`](https://github.com/jouliene/tycho/commit/8b9b5fcd54ed96038940dab45fc5e5d36fec66ba) |
| Dependency download slot capture | One validator referring to missing points | Honest dependency retrieval and catch-up are delayed | tycho [`f2e2a552ad`](https://github.com/jouliene/tycho/commit/f2e2a552ad0d3431facdae96444e6a4d0d30e954) |
| Incomplete request frame allocation | Unauthenticated connected peer | Disproportionate receive memory is retained | tycho [`77bfe91341`](https://github.com/jouliene/tycho/commit/77bfe91341c09bcbcfb0a715a323e6025934e542) |
| Persistent queue state declares the wrong part count | Validator writing state after large pending messages | New nodes cannot read the state for cold boot | tycho [`eadb3b9797`](https://github.com/jouliene/tycho/commit/eadb3b979704f3e425ae29ed14306bac5f95d469) |
| Stalled elector after rejected stored config | Governance update rejected by nodes | Finished election can remain stuck even after repair | tycho [`ddfc918e14`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8) |
| Default query-limit ban of honest peers | A paused validator receiving queued traffic | Honest peers banned for 24 hours and point production can stall | tycho [`77b23aadd1`](https://github.com/jouliene/tycho/commit/77b23aadd10c45f910449d6e1eaa05428fb98fcb) |

The [D2 live-network handoff](live-runs/D2-hostile-runs-handoff.md)
supports the shared-library, destination-address, archive, fee and config
rows; the [ban run](live-runs/d3/D3b-F-step12-13-RESULT.md), the
[governance run](live-runs/d3/D3b-B-step7-RESULT.md) and the
[rc3 rerun](live-runs/d3/RC3-rerun-RESULT.md) record the newer live-network
evidence.

## Problems without a complete fix in the series

- [Issue 01](issues/ISSUE-tycho-01-vset-change-during-pending-switch.md)
  (https://github.com/broxus/tycho/issues/1130): all validators stop permanently when a validator-set key
  block arrives before the pending switch round; the session id stays the
  same. No fix in the series. This is the most important one.
- [Issue 02](issues/ISSUE-tycho-02-startup-panic-after-two-vset-changes.md)
  (https://github.com/broxus/tycho/issues/1131): start-up panic at `dag_round.rs:104` on restart or cold
  boot within `max_total_rounds` of the consensus genesis after two
  validator-set changes. No fix in the series.
- [Issue 03](issues/ISSUE-tycho-03-paused-validator-bans-honest-peers.md)
  (https://github.com/broxus/tycho/issues/1132): [`77b23aadd1`](https://github.com/jouliene/tycho/commit/77b23aadd10c45f910449d6e1eaa05428fb98fcb) shortens the built-in ban to two minutes;
  the limiter itself is unchanged, and explicit 24-hour values in existing
  configuration files still need an operator change.
- [Issue 04](issues/ISSUE-tycho-04-config-values-the-node-cannot-apply.md)
  (https://github.com/broxus/tycho/issues/1133): a design question. [`418e8d5a4b`](https://github.com/jouliene/tycho/commit/418e8d5a4b7d717aa112e990e2718ace54d650ab) adds a command-line
  admission pre-check, [`a008ee7dc5`](https://github.com/jouliene/tycho/commit/a008ee7dc555c3af5b19bc4cf68ce846388f748c) reports whether nodes accept the
  stored configuration, and [`ddfc918e14`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8) lets the elector resume after a
  finished election's stakes were released. The node still freezes on a
  stored value it rejects.

## Caveats

- **Cassadilia.** The series is based on v0.4.8, the line that node v1.0.0
  uses. A trial cherry-pick onto upstream v0.5.0 conflicted in
  `src/wal/manager.rs` and was not resolved, so it is offered as an issue,
  not a pull request.
- **Coordinated upgrades on an existing network.** Several changes are
  consensus-visible. They are fine for a new network started on this code,
  but an existing network needs a coordinated upgrade:
  - VM and executor semantic corrections;
  - dictionary opcodes on a malformed dictionary now exit with code 9;
  - the extra-currency limit now fails sends with exactly three raw entries
    (code 44);
  - queue-frontier completeness changes block content while a shard has no
    contribution;
  - configuration admission;
  - the switch to the Tolk system contracts and the new signed vote payload.

  The live runs used fresh networks only.
- **Library keys.** Before activating the library-key rule on an existing
  network, scan live masterchain state for mismatched library keys.
- **Consensus dependency downloads.** [`f2e2a552ad`](https://github.com/jouliene/tycho/commit/f2e2a552ad0d3431facdae96444e6a4d0d30e954) was squashed from three
  source commits. Never take part of it: one part alone is a panic and a
  hang.
- **Test hygiene.** Plain `cargo test -p tycho-core --lib` dies with SIGSEGV
  or SIGABRT on pure upstream v1.0.0 too: tests that expect a panic share a
  process with a global hook that exits. `cargo nextest`, which upstream's
  own `just test` uses, is clean.
- **Toolchain pin.** Rust 1.99.1 is pinned by `rust-toolchain.toml` only on
  branch `audited`; the series does not raise the minimum supported Rust
  version ([REPORT.md, section 6](REPORT.md#6-dependencies-and-toolchain)).
- **`contracts/BUILD.md`** names [`ddfc918e14`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8) as the elector source commit
  to rebuild from, which is the commit right before the embedding commit in
  this series.

## Verification of the series

At the node series tip, with the library series patched in: every changed
or new commit passed a per-commit `cargo check --tests` of the touched crates
(95 of 95), and the tip passed `cargo nextest run --workspace --features
test,s3 --locked --no-fail-fast` (641 passed, 5 skipped), `just lint`,
`just check_format`, the contract test suite (72 tests in 7 suites) and
`scripts/build-contracts.sh --check`. Every library commit passed
`cargo check --tests`; the library tips passed their own suites (tycho-crypto
7 tests; tycho-types 233 unit tests and 9 doctests with all features;
tycho-vm workspace tests; cassadilia 105 passed, 3 ignored). These checks ran
on the internal series with local path wiring; [RELEASE.md](RELEASE.md) has
the results for the published `audited` tree.

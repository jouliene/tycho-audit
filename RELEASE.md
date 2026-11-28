# Release manifest: audited Tycho v1.0.0

The audited release is tag `audited-v1.0.0` in each of the five forks. In
each fork:

- branch `audit-fixes` is the per-problem fix series on the upstream base
  (the pull-request head);
- branch `audited` is that series plus at most one commit,
  `build: pin the audited libraries by git revision`, which wires the sibling
  library forks by git URL and exact revision so that a plain clone builds.
  It is not meant for upstream. A library whose wiring needs no change has
  `audited` at the series tip;
- tag `audited-v1.0.0` points at the tip of `audited`.

## Repositories

| Repository | Fork | Upstream base | Series commits | `audit-fixes` tip | `audited` tip = tag `audited-v1.0.0` |
|---|---|---|---:|---|---|
| tycho-crypto | https://github.com/jouliene/tycho-crypto | 0.4.0, `460c08eb05a1328485f5c7059a49acb49eda4265` | 1 | [`2065336e1f897592d614ce418ea0e652a3400e10`](https://github.com/jouliene/tycho-crypto/commit/2065336e1f897592d614ce418ea0e652a3400e10) | `2065336e1f897592d614ce418ea0e652a3400e10` |
| tycho-types | https://github.com/jouliene/tycho-types | 0.3.6, `a73951a03e37a4d0728500f35369e4b68a0c80b2` | 8 | [`cf36776dfce813d15908a637d3f7a9a195d9a0f5`](https://github.com/jouliene/tycho-types/commit/cf36776dfce813d15908a637d3f7a9a195d9a0f5) | `5ad3da0ad11f6bff02e4e27cac8bd928cf5d2b3f` |
| tycho-vm | https://github.com/jouliene/tycho-vm | 0.3.7, `2fdfd29f1f23cea5f9c5439a86e263a7d612a760` | 14 | [`e746e967ca268068b8cf9b05f2ad5a622e118237`](https://github.com/jouliene/tycho-vm/commit/e746e967ca268068b8cf9b05f2ad5a622e118237) | `e9f418bf98569492bdb4c9d5b377ac16e182a5e9` |
| cassadilia | https://github.com/jouliene/cassadilia | tag `v0.4.8`, `7208a246a4c53981da0eced9d0b1819a02bda384` | 2 | [`a6b76a26378db90e697d3e4c276ecb0981a8c1f7`](https://github.com/jouliene/cassadilia/commit/a6b76a26378db90e697d3e4c276ecb0981a8c1f7) | `a6b76a26378db90e697d3e4c276ecb0981a8c1f7` |
| tycho | https://github.com/jouliene/tycho | tag `v1.0.0`, `0212f7255ea9633c8bc9451fe3cf8c1af554e880` | 106 | [`058a31570b151b5845541c4145e18503fa32657d`](https://github.com/jouliene/tycho/commit/058a31570b151b5845541c4145e18503fa32657d) | `4fd2941e5e71d5589761a75803ad0f7722bffa61` |

The node depends on cassadilia 0.4.x. Upstream v1.0.0 locks cassadilia 0.4.7;
the audited release uses 0.4.8 with the two fixes above. cassadilia 0.5.0 was
not used because it rewrites the database settings from format v4 to v5 with
no rollback ([REPORT.md, section 6](REPORT.md#6-dependencies-and-toolchain)).

## Node

- Toolchain: Rust 1.99.1, pinned by `rust-toolchain.toml` on branch `audited`
  (the series itself does not carry the pin).
- `Cargo.lock` SHA-256 at tag `audited-v1.0.0`: `3ea9139183d6cb7afcd3c7884a8b4dabf7306a595c7d282fd8b4040175697697`
- Release binary (`cargo build --release -p tycho-cli --locked`) SHA-256:
  `aa0152e12a28619c359f821939faef4fe5d79d8322711c04b5d8303c572ff5fe`
- Test suite at tag `audited-v1.0.0`: 641 passed, 5 skipped (`cargo nextest run --workspace --features test,s3 --locked --no-fail-fast`, from a fresh clone of the tag)

The published tag was checked twice. Before publication, against local
mirrors of the same commits: node suite, `just lint`, `just check_format`,
release build, 72 contract tests, the contract rebuild check, and the
reproduction described in `contracts/BUILD.md` from the public source commit
(two fresh exports, identical hashes). After publication, from a fresh clone
of the tag from GitHub: release build and node suite, with the lock hash
above.

The binary hash is the one of that fresh-clone build on the test server. The
release profile keeps debug information with absolute paths, so a build in
another directory or on another machine gives a different hash. The lock
hash and the contract hashes below are the ones to compare.

### Embedded system contracts

Unchanged from the internally certified tree.

| Contract | Code root | Binary SHA-256 |
|---|---|---|
| Config | `af09e2e7eae6c9aefdf9a746cebce2916abc1bcc4de7b86d5c319bcd35133588` | `c7865f0b673c0b08979168511c516a26b40801e12380d7a31cb5cc79a7cc73aa` |
| Elector | `61a7c5e413a5f2d721b2aba7c25b348ac6540d16ad85bbbe30a0ac3aba8d887f` | `75ffaece7ba33ab65c2440443696d649dbfa6e981d24d96c357233883a0c966e` |
| Slasher | `40ded461b4341365063870246c486bdd33760dc61e96b98478308f7ef8b09369` | `3cb00789b11c75ad9989193037c80ec82575ba3e73c7c2bc02d499c7189c6826` |
| ElectorPoA (built and pinned, not embedded) | `20c4ce8bae04079ced40e5382f0c4d420c9f3a1f36336cd58aafd8ef0967cd92` | `77d6e472efe89d03818ff3b5d7aedd9c5fb6cef4063c57e23409c5fd85dfe1f3` |

The contract compiler is `@ton/tolk-js` 1.0.0 (locked by
`contracts/yarn.lock`); the reproducibility check used Node v22.18.0 and
Yarn 1.22.22.

## Build and verify

```sh
git clone --branch audited-v1.0.0 https://github.com/jouliene/tycho
cd tycho
rustc --version                                  # 1.99.1, from rust-toolchain.toml
cargo build --release -p tycho-cli --locked
sha256sum Cargo.lock target/release/tycho        # compare with the values above
cargo nextest run --workspace --features test,s3 --locked --no-fail-fast
just lint
just check_format                                # uses nightly rustfmt
scripts/build-contracts.sh --check               # rebuilds the contracts and compares roots and bytes
```

`scripts/build-contracts.sh --check` rebuilds the four Tolk entrypoints and
compares their code roots and bytes with `cli/res/contract-code-hashes.json`
and the embedded binaries; `contracts/BUILD.md` describes the reproduction.

Each library can be checked on its own tag:

```sh
git clone --branch audited-v1.0.0 https://github.com/jouliene/tycho-types
cd tycho-types && cargo test --all-features
```

At the published tags the library suites gave (run before publication
against local mirrors of the same commits): tycho-crypto `cargo test` 7
passed; tycho-types `cargo test --all-features` 233 unit tests and 9 doctests
passed; tycho-vm `cargo test --workspace` 240 passed; cassadilia `cargo test`
105 passed, 3 ignored.

## How the published tree differs from the certified tree

The audit certified a tree in which the five repositories were sibling
checkouts wired by local `path` dependencies (internal tag
`audited/v1.0.0`, the same commits as `audited/v1.0.0-rc3`). On that tree:
node suite 641 passed, 5 skipped; lint and format pass; 72 contract tests in
7 suites pass; the contract rebuild check passes; `Cargo.lock` SHA-256
`4d4e2e933df444f900c41a2e77d097c084ecff7ad523e7d4a4f4a0871c0987dd`; release
binary SHA-256 `12fe232e3a5074f50b44e6243bef4d2ec81b5704dbfa6e14f37a1d742473cbf3`.
That binary ran the final live rerun
([live-runs/d3/RC3-rerun-RESULT.md](live-runs/d3/RC3-rerun-RESULT.md)).

The published tree at tag `audited-v1.0.0` differs from it only in:

1. **Library wiring.** The `[patch.crates-io]` entries name the library forks
   by git URL and exact revision instead of a local path. In the node
   `Cargo.lock` only the `source` lines of the patched library crates change;
   every other package keeps its name, version and checksum. This is why the
   lock and binary hashes above differ from the certified ones.
2. **One line of `contracts/BUILD.md`.** It names the public commit of the
   elector source fix, [`ddfc918e140ad5999b2bc9a449fbdd524594acb8`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8), as the source commit to
   rebuild from. That commit's contract build inputs equal those of the
   internal commit it replaces; the embedded binaries and their hashes are
   unchanged.

Commit identities also differ: the published series has the same commit
messages as the internal series and the same trees, except for that one line
of `contracts/BUILD.md` in the node from commit 65 of the series on; only the
author identity and the resulting commit ids change. [SERIES.md](SERIES.md)
uses the published ids throughout.

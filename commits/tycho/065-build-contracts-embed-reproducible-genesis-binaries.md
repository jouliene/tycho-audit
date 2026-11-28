<!-- Series position 65 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/9188af4a36f67839df238bac99be37a1bbe131e3 -->
# build(contracts): embed reproducible genesis binaries

Commit: [`9188af4a36`](https://github.com/jouliene/tycho/commit/9188af4a36f67839df238bac99be37a1bbe131e3)

Problem: The CLI would embed stale Config, Elector, and Slasher BOCs after the source contract fixes, including the released-election recovery.

Impact: New networks would deploy contract behavior different from the reviewed source.

Fix: Build the four Tolk entrypoints with locked `@ton/tolk-js` 1.0.0; embed the final genesis BOCs in one build commit after the elector source fix, then verify code roots and bytes with `scripts/build-contracts.sh --check`. The Elector BOC SHA-256 is `75ffaece7ba33ab65c2440443696d649dbfa6e981d24d96c357233883a0c966e` and its code root is `61a7c5e413a5f2d721b2aba7c25b348ac6540d16ad85bbbe30a0ac3aba8d887f`. Config and Slasher hashes remain as in rc2.

`contracts/BUILD.md` names the preceding commit of this series, [`ddfc918e14`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8), as the elector source commit to rebuild from.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- At the rc3-series tip, local `taskset -c 4,5 yarn test --runInBand` passed 72/72 Jest tests across seven suites. At this build commit and at the tip, `taskset -c 4,5 scripts/build-contracts.sh --check` reproduced all four code roots and BOC byte hashes.
- The [RC3 live rerun](../../live-runs/d3/RC3-rerun-RESULT.md) read the Elector code root `61a7c5e4…887f` from the live account on the four-validator network; two normal rotations and a late-repair sequence completed.
- The contract source fix is the immediately preceding upstream commit; the binary and hash-manifest changes occur only here.

## Compatibility

New genesis deployments use the rebuilt elector. Existing deployed contracts require a separate authorized code upgrade.

Requires: tycho [`ddfc918e14`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8) (recovered elector source).

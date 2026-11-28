<!-- Series position 64 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8 -->
# fix(contracts): resume elections after a finished election's stakes were released

Commit: [`ddfc918e14`](https://github.com/jouliene/tycho/commit/ddfc918e140ad5999b2bc9a449fbdd524594acb8)

Problem: A finished election can lose its `pastElections` entry when stakes unfreeze before the elected set becomes active. The elector then retains the finished election indefinitely.

Impact: Rejected stored configuration can prevent rotation, and even a late configuration repair cannot make the elector announce another election on the rc2 code.

Fix: Clear the stale finished election when its stake record has been released. The contract regression covers the rc2 stall, new election and stake recovery, and an authorized code upgrade of a stalled rc2 elector.

## Verification

- S3 per-commit server `cargo check --tests --features test` for the touched crates: passed; see S3 check record (`gap-check/S3-per-commit.log`, working archive, not published).
- S3 series tip: server `cargo nextest run --workspace --features test,s3 --locked --no-fail-fast` passed 641/641 tests (5 skipped).
- At this source commit and at the rc3-series tip, local `taskset -c 4,5 yarn test --runInBand` passed 72/72 Jest tests across seven suites. At the tip, `taskset -c 4,5 scripts/build-contracts.sh --check` reproduced all four code roots and BOC byte hashes.
- The [rc2 late-repair run](../../live-runs/d3/D3b-B-step7-RESULT.md) left `current_election` finished and `active_id = 0` for 35 minutes after repair.
- In [RC3 live run part 4](../../live-runs/d3/RC3-rerun-RESULT.md), the first tick after S1 stake release cleared the stale election before the repair; two later elections completed, the p1 repair was admitted at key block 527, S1″ became active, S0 stakes were recovered, and S3 rotated in at key block 616. Part 5 completed three rotations and 80/80 transfers during a 20-minute soak.

## Compatibility

Existing networks require an authorized elector code upgrade; embedding the new code affects new genesis only. A finished election whose stake record was released can now be cleared and retried.

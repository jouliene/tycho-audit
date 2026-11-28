<!-- Series position 7 of 106 in tycho. Published commit: https://github.com/jouliene/tycho/commit/5828faae555f4f9d7029d3422e7c71073072a0fc -->
# fix(core): require the requested predecessor for next blocks

Commit: [`5828faae55`](https://github.com/jouliene/tycho/commit/5828faae555f4f9d7029d3422e7c71073072a0fc)

Problem: get_next_block can return a correctly signed masterchain block that does not follow the predecessor requested by the node. A peer can supply such a block.

Impact: The state applier can stop on the unexpected link during sync.

Fix: Check the returned predecessor in archive and live block providers before handing the block to the applier.

## Verification

- Per-commit server crate build check or targeted Rust test: passed; see the S1 handoff for exact commands.
- Upstream series tip: server `cargo nextest run --workspace --features test,s3 --no-fail-fast` passed 618 tests (5 skipped) with sibling library patches.
- Regression test names in the commit diff: `live_get_next_block_rejects_signed_block_with_wrong_predecessor`.

## Compatibility

Non-successor responses are rejected; block format is unchanged.

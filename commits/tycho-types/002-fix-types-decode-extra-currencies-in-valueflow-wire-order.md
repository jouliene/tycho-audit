<!-- Series position 2 of 8 in tycho-types. Published commit: https://github.com/jouliene/tycho-types/commit/9f60dd43def2a2e5ab14d3d776f954ce1aee32e7 -->
# fix(types): decode extra currencies in ValueFlow wire order

Commit: [`9f60dd43de`](https://github.com/jouliene/tycho-types/commit/9f60dd43def2a2e5ab14d3d776f954ce1aee32e7)


Problem: ValueFlow decoding reads the extra-currency references in a
different order from the serialized wire format. A peer can send such a block.

Impact: Decoding can assign currency values to the wrong flow fields or
reject otherwise valid block data.

Fix: Read the references in wire order and cover the serialized layout
with a regression test. Serialization and cell hashes are unchanged.

Compatibility: Decoding of ValueFlow data changes; block encoding does not.

## Verification

- Per-commit build: `cargo check --tests with the sibling tycho-crypto patch; fixture commit also checked with --all-features` — passed on the test server.
- Series tip: `cargo test --all-features (233 unit tests, 9 doctests)`.
- Regression test names added or changed in this commit: `extra_currency_collection`, `assert_value_flow_roundtrip`.

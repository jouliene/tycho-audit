<!-- Series position 5 of 8 in tycho-types. Published commit: https://github.com/jouliene/tycho-types/commit/ecefb84af680f01e5800b862623db87db6f888e2 -->
# fix(cell): enforce slice windows before raw reads

Commit: [`ecefb84af6`](https://github.com/jouliene/tycho-types/commit/ecefb84af680f01e5800b862623db87db6f888e2)


Problem: Several slice guards use narrow arithmetic or omit the current
offset; an exotic slice can also retain a range beyond the cell. A caller
can request reads or range changes outside the actual window.

Impact: Raw reads can cross the slice boundary and reach outside cell data,
while range operations can accept invalid offsets.

Fix: Widen bounds arithmetic, include offsets, and clamp exotic ranges at
the source. Valid in-range slices retain their behavior.

Compatibility: No wire or stored-format change is introduced.

## Verification

- Per-commit build: `cargo check --tests with the sibling tycho-crypto patch; fixture commit also checked with --all-features` — passed on the test server.
- Series tip: `cargo test --all-features (233 unit tests, 9 doctests)`.
- Regression test names added or changed in this commit: `get_raw_respects_slice_window`, `get_raw_rejects_missing_next_byte`.

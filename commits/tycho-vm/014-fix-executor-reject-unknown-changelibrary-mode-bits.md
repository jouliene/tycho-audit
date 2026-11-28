<!-- Series position 14 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/e746e967ca268068b8cf9b05f2ad5a622e118237 -->
# fix(executor): reject unknown ChangeLibrary mode bits

Commit: [`e746e967ca`](https://github.com/jouliene/tycho-vm/commit/e746e967ca268068b8cf9b05f2ad5a622e118237)


Problem: The action phase accepts reserved bits in ChangeLibrary mode.
A contract can submit an action with an unknown bit set.

Impact: Nodes can interpret an invalid library action as a supported mode,
leaving contract library state ambiguous.

Fix: Reject modes outside the defined bit mask. Supported modes retain
their existing behavior.

Compatibility: ChangeLibrary actions with unknown mode bits now fail.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression test names added or changed in this commit: `change_library_rejects_unknown_mode_bits`.

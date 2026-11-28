<!-- Series position 13 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/8bb37f9e230df6f13baeb2bef73c776fe903e353 -->
# fix(vm): propagate dictionary insert errors

Commit: [`8bb37f9e23`](https://github.com/jouliene/tycho-vm/commit/8bb37f9e230df6f13baeb2bef73c776fe903e353)


Problem: DICTADD and DICTREPLACE discard an insertion error for a
malformed dictionary. A contract can execute either opcode on that input.

Impact: The VM can report an ordinary false result instead of the cell
error, masking malformed state.

Fix: Return the dictionary insertion error to the VM. Successful inserts
and genuine absent-key results are unchanged.

Compatibility: Malformed dictionary opcode results now raise an error.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

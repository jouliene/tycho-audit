<!-- Series position 5 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/dae09cd08277bd33c8f3a56356d2ef5d07dc559c -->
# fix(executor): reject unrewritable destination addresses

Commit: [`dae09cd082`](https://github.com/jouliene/tycho-vm/commit/dae09cd08277bd33c8f3a56356d2ef5d07dc559c)


Problem: A send action can carry a variable address that cannot be
rewritten to a standard destination. A contract can create that action.

Impact: The executor may commit an invalid outbound message instead of
returning the documented action error.

Fix: Reject only destinations that cannot be rewritten, including the
extended-workchain cases, and retain valid 256-bit variable rewrites.

Compatibility: Invalid send destinations now fail the action phase.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.
- Live four-validator evidence: D2 S2 sent 8-bit masterchain `addr_var` destinations from shard and masterchain sources. The baseline nodes exited; the fixed transactions aborted the send action with code 36, created no outbound message, and the network advanced after restart. See [D2 handoff](../../live-runs/D2-hostile-runs-handoff.md).

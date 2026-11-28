<!-- Series position 4 of 14 in tycho-vm. Published commit: https://github.com/jouliene/tycho-vm/commit/32f107a28ebb63f0257ef4b0a174424b8747b836 -->
# fix(executor): bound public library validation

Commit: [`32f107a28e`](https://github.com/jouliene/tycho-vm/commit/32f107a28ebb63f0257ef4b0a174424b8747b836)


Problem: Public library validation walks a shared dictionary without a
limit tied to distinct cells. An external deployment can submit this shape.

Impact: Compute admission can spend unbounded work on repeated dictionary
structure and stall block execution.

Fix: Bound the walk by distinct cells and reject an invalid library key.
Keep valid public library deployment behavior unchanged.

Compatibility: Invalid external StateInit libraries now fail admission.

## Verification

- Per-commit build: `cargo check --tests for each touched crate with sibling crypto/types patches` — passed on the test server.
- Series tip: `cargo test --workspace (passed)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.
- Live four-validator evidence: D2 S1 sent shared-subtree StateInit messages. The baseline paused or stopped observable block production; the fixed network omitted the inputs, advanced after restart, and matched 239 common stored masterchain IDs. See [D2 handoff](../../live-runs/D2-hostile-runs-handoff.md).

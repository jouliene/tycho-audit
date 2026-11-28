<!-- Series position 1 of 2 in cassadilia. Published commit: https://github.com/jouliene/cassadilia/commit/591fef254c4829b5606818eaec3d925368df3ae0 -->
# fix(wal): recover torn tails without losing committed entries

Commit: [`591fef254c`](https://github.com/jouliene/cassadilia/commit/591fef254c4829b5606818eaec3d925368df3ae0)


Problem: A crash or failed append can leave a partial WAL tail. Replay can
mistake zeros for a seal, trust damaged lengths, or skip an acknowledged
entry. A process kill or storage failure can trigger these states.

Impact: Recovery can lose committed CAS data, refuse a recoverable log, or
continue with an invalid segment boundary.

Fix: Parse plausible operation lengths, repair only torn tails, sync new
segment directories, and bound repair work. Refuse ambiguous damage rather
than discard an acknowledged entry.

Compatibility: WAL recovery accepts additional torn-tail states while
preserving the v0.4.8 segment format.

## Verification

- Per-commit build: `cargo check --tests` — passed on the test server.
- Series tip: `cargo test (105 passed, 3 ignored)`.
- Regression test names added or changed in this commit: `empty_operation_is_rejected_without_consuming_a_version`, `assert_large_torn_tail_repair_is_bounded`.

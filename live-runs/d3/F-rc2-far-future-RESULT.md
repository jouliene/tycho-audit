# RC2 honest nodes under far-future point injection

**Live-network liveness PASS; full Part F comparison pending.** The original
server `RESULT.md` says `FAIL` because the D3 runner's `awk` summary used a
bare `count++` pattern, which printed every matching sample and made its
numeric comparison fail. This was a harness defect after all 48 minute
measurements and the final four-node agreement were recorded. The original
file is preserved in `F-evidence/d3-f-rc2-far-future-a1/RESULT.md`. The
corrected `awk` summary produced `3, 233, 230, 116292, 148676, 32384,
152408` for node 1; the runner source was fixed before the next mode.

- Network `d3-f-rc2-far-future-a1`, global ID `-20263001`, 15 minutes,
  21:16:15–21:31:15 UTC on 2026-11-27. Full four-node logs and databases:
  `<server-workdir>/net/d3-f-rc2-far-future-a1/`. No Tycho process remained after
  the run.
- Honest frozen RC2 binary SHA-256:
  `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
  Separate Byzantine test binary SHA-256:
  `b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.
  The live node-4 process path, hash and `TYCHO_BYZANTINE_TESTNODE=far-future`
  environment were verified.
- All three honest nodes recorded the same persisted moderator event,
  `broadcasted far-future point: PointId( be5e05d8 @ 1000006 # 2d4cc2b6 )`.
  Their event JSON is in the local evidence directory. This stored event is
  absent from the ban metric and ordinary logs; the zero log counters in the
  analyzer are not evidence that injection was absent.
- At 21:25:12–21:29:21 UTC, node 4's broadcast-dispatch count rose from
  19,812 to 28,818: 9,006 requests in 249 seconds, about 12/s per honest
  peer. The three honest responder counts rose from roughly 10,240 to 14,897
  each, including normal peer traffic. See `f-far-future-live-query-counts.tsv`.
- The 48/48 honest minute rows are structurally and quantitatively complete,
  with zero status failures. Every minute showed a common MC block ID across
  nodes 1–3. Each progressed from MC 3 to MC 233 (+230); consensus rounds
  rose by 2,985–2,986. The final agreement sample also included node 4 at
  the same MC 233 block ID.
- RSS (KiB) node 1: 116,292→148,676, peak 152,408; node 2:
  114,484→146,844, peak 150,868; node 3: 117,596→150,664, peak 150,664.
  Startup growth dominated the full-run slope. Over minutes 5–15, fitted
  slopes were +24, −190 and +723 KiB/min. No runaway growth or block stall
  appeared within 15 minutes. A paired RC1 run is needed to attribute this
  memory trajectory to the fix.

The runner's raw `f-far-future-summary.tsv` is malformed by the `awk` bug and
must not be used as data. Use the minute TSV and `analysis.json`. The full
node logs contain repeated `Next anchor is unknown, waiting` warnings during
normal progress; these did not coincide with a halt. No moderator ban was
observed, and the persisted journal has the far-future event on each honest
node. The local evidence is a compact copy; full logs and databases remain
server-side.

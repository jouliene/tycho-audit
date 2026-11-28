# F: withhold mode, paired RC2/RC1 comparison

**PASS for 15-minute honest-node liveness and agreement in both runs;
sustained unbanned forged-point pressure was not reached.** The RC2/RC1
run names were `d3-f-rc2-withhold-a1` and `d3-f-rc1-withhold-a1`, with
network IDs `-20263004` and `-20263014`. Honest RC2 binary SHA-256 was
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`;
honest RC1 binary SHA-256 was
`95b81401dbd5d62857e184581d6a96ff98c2a5c3150686e68abbbb8235e94aba`;
the separate test-only binary SHA-256 was
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.

| Honest build | Common MC first→last | Consensus-round advance per node | Test-node broadcast dispatcher count minute 0→15 | Persistent `InvalidPoint` events / bans per honest node | Mean RSS increase |
| --- | ---: | --- | ---: | --- | ---: |
| RC2 | 3→230 | 2,987/2,988/2,988 | 84→84 | 9/9, 9/9, 9/9 | +19,713 KiB |
| RC1 | 3→231 | 2,990/2,989/2,989 | 90→90 | 5/5, 8/8, 7/7 | +18,583 KiB |

All minute status samples and final same-run block-ID agreement checks
succeeded. The injector delivered an early burst, and each honest node
banned the test peer for invalid skipped-round points. The unchanged
dispatcher counters and bans mean the remaining window mainly measured
three honest validators with the fourth withholding. The stdout-derived
ban counter was zero in both runs; the persistent journals supplied the
actual ban evidence. Neither run establishes the review's sustained
global-starvation attack or one-round partition capture.

RC2 whole-run RSS slopes were +1,000/+1,670/+1,047 KiB/min; RC1 slopes
were +1,399/+829/+1,388 KiB/min. These positive short-run slopes do not
prove flat memory or a meaningful difference between versions. Compact
minute heights, rounds, memory, CPU, download/filter metrics, injector
counters, moderator journals and agreement are in
`F-evidence/d3-f-{rc2,rc1}-withhold-a1/`; full four-node logs and
databases remain under the matching server `<server-workdir>/net/` paths.
Both networks stopped with zero Tycho processes. The RC2 single-run
detail is in `F-rc2-withhold-RESULT.md`.

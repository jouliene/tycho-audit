# Far-future Byzantine validator: fixed RC2 versus unfixed RC1

**RC2 memory bound supported by paired live measurements.** Both 15-minute
networks continued to produce common masterchain blocks among all three
honest validators. Under the same test-only `far-future` injector, RC1's
resident memory grew almost linearly while RC2's stayed in a narrow range
after startup. This is a 15-minute observation, not a proof of an indefinite
bound or an RC1 OOM event.

| Honest version | Network | MC start→end | Mean honest RSS start→end (KiB) | Mean 15-min RSS increase | Mean fitted RSS slope |
| --- | --- | ---: | ---: | ---: | ---: |
| RC2 `audited/v1.0.0-rc2` | `d3-f-rc2-far-future-a1` | 3→233 | 116,124→148,728 | 32,604 KiB | 1,444 KiB/min |
| RC1 `audited/v1.0.0-rc1` | `d3-f-rc1-far-future-a1` | 3→230 | 121,939→767,067 | 645,128 KiB | 42,614 KiB/min |

The RC1 15-minute increase was **19.8×** the RC2 increase, and its fitted
whole-run slope **29.5×** higher. In RC2's later minutes 5–15, fitted slopes
for nodes 1–3 were +24, −190 and +723 KiB/min. RC1 nodes each grew by roughly
42,000–43,000 KiB/min across all 16 points. RC1's peak/final RSS was
770,444/770,444, 767,636/767,636 and 763,120/763,120 KiB; RC2's peaks were
152,408, 150,868 and 150,664 KiB. The network traffic and chain history
cannot be identical across separate genesis runs, so the result is strong
comparative evidence, not an exact controlled memory allocation trace.

The RC2 honest nodes each persisted a moderator rejection of the signed
point at round 1,000,006; RC1 journals contained only `NodeStarted` and no
ban. RC1's honest broadcast responder counts rose to 17,016–17,018 by minute
15, and its broadcast-filter flush timer count to 3,022. RC2's live node-4
broadcast dispatcher count rose 9,006 in 249 seconds (~12 requests/s to each
honest node). The injector's selector and separate binary SHA-256 are in each
run's provenance. RC1 did not stall before the 15-minute stop, so no OOM or
consensus-liveness failure is claimed for it.

The raw runner `RESULT.md` for RC2 incorrectly said `FAIL` due to its own
post-measurement `awk` summary bug; its complete minute data and final common
MC 233 block ID establish the network result. The runner fix is committed.
The RC1 runner reported `PASS` because its gate checked liveness and ignored
memory slope; the high-growth trajectory is the comparison finding. See
`F-rc2-far-future-RESULT.md` and `F-evidence/d3-f-{rc2,rc1}-far-future-a1/`
for raw compact measurements and analyzer output. Full four-node logs and
databases remain on the server under the corresponding
`<server-workdir>/net/d3-f-*-far-future-a1/` directories. Both networks were
stopped with zero Tycho processes left.

Frozen RC2 binary SHA-256:
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
Honest RC1 comparison binary:
`95b81401dbd5d62857e184581d6a96ff98c2a5c3150686e68abbbb8235e94aba`.
Byzantine test binary:
`b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852`.

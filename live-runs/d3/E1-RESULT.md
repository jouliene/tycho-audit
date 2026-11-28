# Part E1 large-state external-message measurement

**PASS for delivery and measurement completeness.** The four-validator frozen
RC2 network `d3-rc2-large-e1-a1` contained a base-workchain account with
64,020 on-chain `storage_used.cells` (6,142,468 bits) after 16 non-aborted
growth transactions. The 100-message toggle stream changed one root bit per
unique external message; 100/100 destination transactions were confirmed,
100/100 were non-aborted, and the account storage cell count stayed 64,020.
The analyzer reported `measurement_complete=true` with no warnings.

Frozen RC2 node binary SHA-256:
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.
Separate generator SHA-256:
`21ab88d30991b7ee8c0b995dfbf41c11ff706c51ac3ed85aed48058fb7a82c2f`.

| Measurement | Three-minute baseline | Stream window |
| --- | ---: | ---: |
| Shard block interval, local collation events | 60.276 s mean (2 intervals) | 1.205 s mean (11 intervals) |
| Masterchain block interval, local collation events | 3.545 s mean (50 intervals) | 1.205 s mean (11 intervals) |
| Shard collation time, histogram mean | 1.483 ms (12 node-block observations) | 64.723 ms (48 observations) |
| Masterchain collation time, histogram mean | 1.878 ms (204 observations) | 1.458 ms (48 observations) |
| Mean node CPU, one core = 100% | 2.515% | 9.111% |

The 100 transactions occupied 12 shard blocks: mean 8.33 and maximum 10
transactions per occupied block. Gas was exactly 1,057 per transaction; gas
fees were 1,057,000 nanotokens each. Mean total fee was 2,058,868.83
nanotokens, and all 100 total fees summed to 205,886,883 nanotokens
(0.205886883 coins). The observed shard collation increase was 63.240 ms per
node-block; dividing it by the mean fee of 0.01715724 coins per occupied
transaction block gives about **3.69 seconds of per-block collation-time
difference per coin spent**. This normalization describes the measured run,
not a marginal causal price. Stream CPU was 5.98 total node-CPU seconds over
the four nodes, or 29.05 node-CPU seconds per coin spent.

The shard chain produced blocks much more frequently during traffic because
the baseline shard was nearly idle; these intervals do not show a production
slowdown. The collation histogram does show a 43.6× longer mean shard
collation step while processing this traffic, still far below the observed
1.205-second block interval. Masterchain collation did not increase in this
window. The stream's elapsed window includes submission and destination
confirmation. Histograms and CPU/RSS cover whole nodes, and the block
intervals come from local collation logs rather than independently decoded
canonical block headers. The per-coin ratios must therefore not be read as
causal estimates for this contract alone.

Compact local evidence is in `E1-evidence/`: `summary.json`, both on-chain
account snapshots, transaction rows with fees/gas/block placement, block
intervals, CPU samples, collation summaries, and event timestamps. Complete
node logs and databases remain on the server under
`<server-workdir>/net/d3-rc2-large-e1-a1/`. The network remains live for E2/E3;
it must be stopped after those tests.

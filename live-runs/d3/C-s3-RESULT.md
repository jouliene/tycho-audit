# Part C S3: highly compressible block and archive

**Result: PASS.** Release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`. Tycho and all four sibling repositories at `audited/v1.0.0-rc2`.

On `d3-rc2-kill-a1`, a funded `ACCEPT` account activated with the D2 S3 init message, then accepted the 450-leaf highly compressible body. All four RPC sends returned no error for either message. Both destination transactions succeeded without abort (`C-s3-{init,body}-transaction.json`); the body transaction BOC was 75,704 base64 bytes. Over 300 seconds after delivery, all 84 status queries succeeded and common MC height advanced 615→700. Archive 601 was then present on all four nodes (about 180 KB per node; `C-s3-archives-after-701.txt`).

All four validators were cleanly stopped and restarted. Nine samples over 120 seconds yielded 36/36 healthy queries and MC 716→750. Node 5 started with new keys and an empty database, downloaded archive 601 from a peer (`C-s3-joiner-archive-log.txt`), synced as a nonvalidator, and retrieved the body transaction through its own RPC (`C-s3-joiner-body-confirmed.json`). A stored-block comparison of all five nodes found 769 common keys (725 MC, 44 shard), zero mismatches. Full logs and databases remain under `<server-workdir>/net/d3-rc2-kill-a1/`.

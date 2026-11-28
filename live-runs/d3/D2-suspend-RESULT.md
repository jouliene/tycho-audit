# Part D item 2: suspension past the round window

**PASS, recovered by `SIGCONT` without restart.** The E2 combined run on
`d3-rc2-large-e1-a1` suspended validator 4 for 30, 120, and 360 seconds
while the other three validators and external-message traffic continued.
After the six-minute suspension, it matched the healthy MC347 within
10.268 seconds. The shorter pauses also recovered within 11.057 seconds.
Four-node stored block IDs matched at each caught-up snapshot and across
565 common MC/shard keys at the end. No panic or `block_mismatch: true` was
found in node 4's gap logs; queue sync-to-applied-block processing did occur
on resume. No restart fallback was needed. See `E2E3-RESULT.md` and
`E2-gap-recovery.tsv` for the complete combined evidence and server log paths.

Frozen RC2 binary SHA-256:
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.

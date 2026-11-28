# E1 measurement preflight correction

Frozen RC2 binary SHA-256:
`25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7`.

The first `measure-e1.sh` invocation (`e1-authoritative`) exited before
baseline sampling and before sending any toggle. The installed server
`nekoton.StorageUsed` binding exposes `cells` and `bits` but not
`public_cells`; the account-snapshot code raised `AttributeError` on that
optional field. This is a test-harness API mismatch, not a frozen RC2 runtime
result. The incomplete preflight directory remains on the server at
`<server-workdir>/net/d3-rc2-large-e1-a1/large-state/e1-authoritative/`.

The measurement script now records `public_cells: null` when the binding does
not expose it; on-chain cell and bit counts remain required. Shell syntax and
the analyzer fixture passed after the correction. The retry uses a new label
and the same live network and already grown account.

# Part F binary provenance

**Builds completed; live result pending.** Frozen RC2 release binary SHA-256: `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7` from Tycho tag `audited/v1.0.0-rc2` commit `f1236188d` and all four sibling repositories at `audited/v1.0.0-rc2`.

| Purpose | Source | Build | SHA-256 |
| --- | --- | --- | --- |
| Three honest RC2 validators | RC2 tag `f1236188d` | Repository `TYCHO_BUILD_PROFILE=release just build`, slug `rc2` | `25562000ba76305b68ad8e827e9c66546c61640a20ebb31f37c175568f3c93b7` |
| One deliberately misbehaving validator | `audit/y1-byzantine-testnode` commit `e06ab0076`, based on RC1 | `cargo build --profile release --bin tycho --features byzantine-testnode`, slug `d3-byz` | `b4829f853cecabc97ca64443c0c46b3470a1d0352b96563e14791844f2237852` |
| Three honest RC1 comparison validators | RC1 tag `f9e3884c` | Repository `TYCHO_BUILD_PROFILE=release just build`, slug `d3-rc1` | `95b81401dbd5d62857e184581d6a96ff98c2a5c3150686e68abbbb8235e94aba` |

Both auxiliary builds used `remote-cargo.sh` with distinct source and target slugs and cores 0–15. Their build logs are `F-byz-build.log` and `F-rc1-build.log`. `prepare-network.sh` accepts optional `D3_NODE4_BIN` and `D3_NODE4_MODE` to launch only validator 4 with the test-only binary and one of the injector's `TYCHO_BYZANTINE_TESTNODE` modes; it writes node 4's binary hash and mode into the server run directory. No Part F live pass is inferred from compilation.

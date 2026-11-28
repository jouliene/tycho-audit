<!-- Series position 3 of 8 in tycho-types. Published commit: https://github.com/jouliene/tycho-types/commit/120c5cff7f6782e6e020db6badc380487f45d30b -->
# test(types): align feature-specific model fixtures

Commit: [`120c5cff7f`](https://github.com/jouliene/tycho-types/commit/120c5cff7f6782e6e020db6badc380487f45d30b)


Problem: Model fixtures assume the default feature layout when Tycho and
other optional features are enabled. Maintainers trigger this in broad checks.

Impact: Feature-specific test builds can fail or exercise the wrong fixture,
hiding regressions in those configurations.

Fix: Adjust block, config, and shard test fixtures for their feature guards.
Production decoding and validation are unchanged.

Compatibility: No wire or stored-format change is introduced.

## Verification

- Per-commit build: `cargo check --tests with the sibling tycho-crypto patch; fixture commit also checked with --all-features` — passed on the test server.
- Series tip: `cargo test --all-features (233 unit tests, 9 doctests)`.
- Regression coverage is in the touched crate tests; the commit adds or updates assertions in existing test functions.

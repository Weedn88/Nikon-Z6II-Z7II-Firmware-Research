# Validation status and safety limits

| Validation area | Status |
|---|---|
| Input identity | 19 baseline hashes matched in recorded audits |
| Source identity | 11 pinned revisions verified in subsequent audits |
| Isolated native routines | Selected cases executed; see [results](2026-12-14-offline-results.md) |
| Offline profile planner | 14 tests passed; all 5 profile counts confirmed |
| Stock Z6 II guest UI in QEMU | Observed; see [D11 stock runtime study](../research/z6ii-qemu-af-runtime.md) |
| Own RAM-module query and native getter return | Reported by manifest-matched D11-R3Q evidence; see [module progression](z6ii-native-module-d11.md) |
| Reversible native write/readback | D11-R3Q probe prepared; live test pending |
| Own modified firmware boot / physical boot | Not verified |
| Synthetic target tools | 16/16 execution tests and 14/14 readiness checks passed (AP-053-R2; repeat passed) |
| Synthetic foundation | Seven D01 steps completed; see [development results](synthetic-development.md) |
| Feature planning registry | D02-R1: 11 methods, 4,186 selection cases, 2 CLI checks |
| Native module format and ABI | Open |
| Physical memory and resource budgets | Open |
| Recovery | Not verified |
| Hardware validation of combined Z6 II development | None |
| Test build and flashing | Not authorized |

The historical AP-032 audit identified twelve gates. Two were verified (reference integrity and pinned source versions); eight remained open (toolchain, memory and resources, native boot, module ABI/hooks, licensing/provenance, exact-model recovery, staged rollback and safety validation); two authorization gates were not met.

AP-035 recorded seven proposed validation stages and 43 planned checks. The research must establish failures and recovery before a physical test is contemplated. All native protection functions remain mandatory. No successful isolated test is a promise of flash acceptance or safety.

[Independent reconciliation of recorded outcomes](record-reconciliation.md) checks uniqueness, expected/actual fields and static matrix consistency without adding execution tests.

[Validation gates and recovery requirements](gates-and-requirements.md) records the original gate statuses, 43 planned checks and ten unverified recovery conditions.

AP-054-R3 confirms complete planning coverage, not implementation compatibility. No new native HDMI execution or physical measurement was added after the historical baseline. See [gate update](gates-and-requirements.md) and [toolchain evidence](../BUILD.md).

AP-PUB-002 records isolated development approval, not authorization for a native camera firmware image or flashing. The later synthetic build has no RWX LOAD segments, but native memory permissions remain unverified. At that historical stage no own QEMU boot result was present; later stock-guest and RAM-module evidence is recorded below. See [synthetic development evidence](synthetic-development.md) and [delta audit](../research/delta-audit.md).

## Z6 II development continuation (v0.10.0)

[Development and validation D02-R2–D11-R3D](z6ii-development-d02-d11.md) records D10-R8's 1,870/1,870 distinct revalidated methods in 72 suites, plus D11's 56 new C method identities (1,926 accumulated, not jointly rerun). D11-R3C passed 56 host C methods and 86 Unicorn executions. [Stock QEMU runtime evidence](../research/z6ii-qemu-af-runtime.md) separately confirms access to the original C1.70 guest UI and selected AF interfaces. No own modified image boot, complete native feature acceptance, hardware validation or physical recovery is established. Earlier test counts are historical, not additional independent executions.

## VM delta through D11-R3Q (v0.11.0)

[Native AF backend and RAM module progression](z6ii-native-module-d11.md) reports a manifest-matched summary of own module execution and native getter return in the stock QEMU guest. Reversible native writes, safe task context, generation/ownership provider, complete AF behaviour and physical validation remain open. R3M/R3O-FIX1/R3Q record 52 additional host methods separately from the prior reconciled inventory. No independent live rerun was performed for this update.

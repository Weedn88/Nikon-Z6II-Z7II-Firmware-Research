# Validation gates and recovery requirements

This is an evidence-based statement of outstanding conditions, not an installation guide. It distinguishes verified identity checks, required technical validation and authorization.

## AP-032 gate inventory

| Gate | Requirement | Recorded status |
|---|---|---|
| G01 | Original and reference integrity: 19 matching SHA-256 identities | Verified |
| G02 | Pinned source revisions | Verified |
| G03 | Complete target compiler, linker and target ABI | Open |
| G04 | Target memory map and measured resource budget | Open |
| G05 | Complete native boot validation | Open |
| G06 | Module ABI and hook ownership | Open |
| G07 | File-level license and provenance | Open |
| G08 | Recovery for the exact target revision | Open |
| G09 | Independent staged test and rollback plan | Open |
| G10 | Thermal, storage and battery safety validation | Open |
| G11 | Explicit test-build approval | Not authorized |
| G12 | Explicit flashing approval | Not authorized |

Later AP-037, AP-038, AP-051 and AP-052 work added evidence about specific open gates but did not satisfy them. Identity checks do not establish updater acceptance.

## AP-035 staged validation plan

| Stage | Planned checks | Scope |
|---|---:|---|
| V01 | 4 | Source selection, host/ABI/provenance and native anchors |
| V02 | 5 | Object generation, linking/relocations and reproducible target output |
| V03 | 10 | Synthetic loader success and failure handling |
| V04 | 5 | Native boot, memory, fallback and recovery |
| V05 | 10 | Native input and temporary AF-area control |
| V06 | 5 | Combined resource, settings and protection contracts |
| V07 | 4 | Separately authorized physical validation |
| Total | 43 | Planned, not completed |

The first six stages remain open in the recorded plan. Stage seven is not authorized. The 14 offline configuration-planner checks and 3,306 isolated HDMI cases do not satisfy these 43 planned checks.

## AP-052-R1 recovery requirements

| ID | Failure or condition | Required evidence |
|---|---|---|
| R01 | Module absent | Native camera behavior remains available |
| R02 | Invalid or incompatible module | Rejection before module execution |
| R03 | Partial initialization failure | No invalid hooks or task references |
| R04 | Host fails | Independent native startup path |
| R05 | Return to original firmware | Verified original-version reinstallation |
| R06 | Failed firmware update | Separately verified recoverability |
| R07 | Camera fails to boot | Independent recovery capability |
| R08 | Wrong firmware variant | Rejection before a test image is produced |
| R09 | Critical temperature or power | Original protective mechanisms remain effective |
| R10 | Unresolved firmware intervention | No hardware-validation authorization |

All ten are recorded as **not independently verified**. Community reports about a card-based module fallback or a successful emulated host series are not evidence of reinstallation or hardware recovery.

[Recovery evidence](recovery-evidence.md) · [AF control contract](../research/af-control-contract.md) · [Loader safety](../integration/loader-safety.md)

## Gate update after AP-053 and AP-054

G01 and G02 retain verified identity status (19 inputs and 11 pinned revisions in the later audits). G03's synthetic compiler/linker/objcopy subtests now pass, but the native ABI and real module format remain open. G04–G10 remain open; G11 and G12 are not authorized. The 14 synthetic readiness checks are not the 14 configuration-planner cases, and neither replaces the 43 planned validation checks.

AP-054-R3 has complete structural catalogue coverage and all 23 known/hypothesized conflict candidates preserved, but zero semantic implementation approvals. Plan approval, isolated development, actual firmware building and physical testing must be distinguished. No combined firmware, camera boot, protection-path validation or physical recovery is established.

## Gate update after synthetic D01/D02-R1

D01-R1 records approval of the integration and HDMI planning documents and isolated development. It does not authorize G11 or G12. D01-R2–R7 establish synthetic lifecycle, ABI, memory, build, loader and transactional evidence (see [development results](synthetic-development.md)); no exact correspondence to all 43 AP-035 planned checks is asserted. G03's target tools and synthetic ABI have stronger evidence, but native module format/ABI, cache and actual permissions still require validation. G04–G10 remain open: both host placements are blocked, native boot and hook/rollback behavior are not verified, source reuse rights remain file-specific, and physical recovery and original protection are unproved. D02-R1 validates feature selection, not activation. Native firmware building and flashing remain not authorized.

## Current gate interpretation through D11-R3Q

The AP-032/AP-035 tables above are historical requirements, not a new independent pass/fail execution. The [current validation summary](README.md) distinguishes stock QEMU boot/UI, natural native property-call observations, a reported own RAM-module getter milestone and the still-prepared R3Q write probe. G03/G05/G06 have additional partial evidence; none is declared closed. No complete native feature is accepted. G11 in the historical matrix concerns an actual native test firmware image, not the later isolated RAM-only or stock QEMU research scope. A modified-image build/boot remains unverified; hardware flash approval (G12) and physically verified recovery (G08) remain absent. No new authorization is conferred by documentation.

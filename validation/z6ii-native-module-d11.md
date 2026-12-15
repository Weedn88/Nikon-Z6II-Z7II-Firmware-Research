# Z6 II C1.70 — native AF backend and RAM module progression (D11-R3M–R3Q)

Snapshot from the read-only VM delta audit at 2026-12-15 16:15:21 CET. This continues the [isolated development record](z6ii-development-d02-d11.md) and [stock runtime investigation](../research/z6ii-qemu-af-runtime.md). Evidence here consists of filtered VM metadata and selected manifest-checked archive summaries, not independently repeated native execution or a review of the complete raw traces.

## Progression after the AF-ON status-bit discovery

| Package | Recorded result | New host test methods | ARM32 executions |
|---|---|---:|---|
| R3M | Nikon-specific AF backend and read-only probe staged; 594 candidate files | 32 | 64 new + 112 regression Unicorn executions; 4 separate probe mock executions reported |
| R3O (initial) | Failed or incomplete module attempt; superseded | 0 | No accepted result |
| R3O-FIX1 | Project-owned position-independent RAM module staged; 601 candidate files | 14 | 28 new Unicorn executions |
| R3O live QEMU | Module query executed and original Nikon getter returned, per accepted QEMU summary retained in R3Q | Not added | One recorded milestone, not a complete native ABI validation |
| R3Q | Reversible write/readback probe staged; 609 candidate files | 6 | 10 mock ARM32 executions |

The three successful development packages record 52 additional host test methods. They are reported separately from the 1,926 previously reconciled identities: the filtered audit does not contain a complete new test-identity reconciliation for all three packages. Do not equate mock executions with stock-guest tests or sum repeated regressions as new cases. None of these candidates was promoted.

## Backend integration decisions (R3M)

The existing Hold/Release transition and rollback machinery was reused. The expanded opaque area-state domain records photo focus mode, primary area and both remembered submodes. This changes the own structure layout and requires dependent sources to be rebuilt; it is not a stable binary ABI.

- Resolve desired temporary state at the rising edge, ignore an initially held input until a neutral sample, and disallow handoff without a neutral observation.
- Do not modify unrecognized raw values, including focus mode zero. Restore only owned state. Unknown effects require quarantine and no automatic retry.
- A stock compare-and-swap interface has not been demonstrated. A real provider must establish native task context/exclusion and a generation covering all relevant writes, including same-value and ABA changes. Such a provider has not been implemented.
- The combined setter's one-argument ABI and mode setter return convention are still assumptions for integration. Every write needs readback. Changing an inactive submode by temporarily selecting it before restoring the active mode is a candidate procedure only.
- Getter/Setter Thumb pointers and input masks agree with the previously documented C1.70 runtime anchors. The read-only probe uses the getter and does not issue property writes. Two key-state observations do not make a property snapshot atomic.

Native subject tracking and actual 3D tracking remain separate, unverified capabilities.

## Own module execution milestone (R3O)

R3O-FIX1 reports position-independent linking/tests at two analysis bases, 0x20010000 and 0x30010000. These addresses are test bases, not approved native placement. The module uses an own ABI and the pinned qemu-expeed RAM loader revision 2a29e303ead1888c52a3b2e3fcb9c70c4cb2e209.

The filtered VM audit reports an R3Q archive member matching its manifest: an accepted QEMU summary with status `QEMU_MODULE_QUERY_AND_NIKON_GETTER_RETURNED`. It records the module query and native camera probe executed, and stock inputs unchanged. This advances the evidence beyond isolated Unicorn replay: an own RAM module and a call returning from the stock getter are reported in the emulated EXPEED guest. The full raw QEMU trace was not included in the metadata audit, so exact return values, register preservation, task context, exclusion and the complete read ABI have not been independently reconciled here. This is not boot of an own modified firmware image.

## Reversible write probe (R3Q)

The recorded baseline tuple is [1, 6, 0, 1]; the planned next experiment is `QEMU_NATIVE_AREA_601_602_601_READBACK` in a disposable guest. Restore is conditional on a matching intermediate state, not unconditional restoration of stale settings. The write probe is staged and its mock tests passed. The audit explicitly records native property write testing false, native task context false and revision ownership false. No live write or restoration success by the project-owned probe is established by R3Q; distinguish this from the natural stock setter return observed in R3G. The baseline tuple is a contract field rather than a newly observed register trace in this audit.

## Evidence references and scope

The VM audit reports selected manifest entries matched for the R3M native AF evidence archive (4/4), R3O-FIX1 native module archive (2/2), initial R3O archive (1/1), and R3Q native write archive (3/3). The separate R3M read-probe kit has one selected member without a matching manifest entry. The accepted live QEMU summary in R3Q is a manifest-matched member. These checks cover selected metadata only, not full archive contents.

| Source export | Reported SHA-256 |
|---|---|
| D11-R3M native AF evidence | 705cb5b32dbde1c907d98c86db62bd79ed73e8695ae4f3bc43ac885efe9968a1 |
| D11-R3O-FIX1 native module export | 567c132150684903178401df59da1619da714e873128cb3309527046ce04818e |
| D11-R3Q native write export | 941ee18379c56827cc025d824877fda7bff2ec2f3915043b86d9fae0f63c44b2 |

No source, Nikon firmware, executable payload, full disassembly or raw logs are distributed. Full native AF Hold/Release, actual optical tracking, verified write/readback/restoration, safe scheduling and revision provider, native image build, physical recovery and permanent installation remain open. No new development or test execution was performed for this documentation supplement.

## Later reconstruction export (16:42 CET)

[Native AF reconstruction](../development/native-af-module.md) includes the R3S scheduled hold-probe contract and R3V staged T-Kernel task probe. The R3V summary reports prior QEMU native write confirmed; complete raw trace and exact readbacks are absent in this export. R3V itself reports six new host cases and eight host regression cases, no ARM32 mock executions, no native task/context or revision verification. No own modified image or native production task is accepted. Earlier R3Q pending status describes that earlier snapshot.

## Reconstruction re-evaluation (v0.12.1)

The subsequent 16:42 CET reconstruction export preserves the raw-values fields of the accepted R3O QEMU summary (from R3Q), which were absent from the earlier filtered audit view. The recorded launcher return code is 0. The returned module-query fields report ABI 1, target 0x01700062, state size 224, alignment 4, AF state 4, journal count 0, uncertainty 0 and abort-pending 0. The getter probe reports focus/area/sub4/sub6 = [1,6,0,1] and key word 0x00020200 both before and after the reads. The summary explicitly sets atomic_snapshot=false. These values reconcile the getter baseline and own module query, not actual optical focus, mode-label certainty, safe task exclusion or a complete native calling convention. The full raw trace was not supplied; these are reviewed summary fields, not independent live measurements. The earlier baseline-only statement applies to the earlier filtered view.

R3V's prior-write-confirmed flag remains a report without the corresponding raw write/readback/restore trace in this export. R3V itself is staged and native_property_write_tested=false. No live task success or native revision provider is established. See [independent layout checks](../development/build-and-verification.md#independent-reconstruction-checks-v0121).

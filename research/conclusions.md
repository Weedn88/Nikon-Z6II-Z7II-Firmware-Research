# Findings and research limitations

## Principal comparative results

This research examines Nikon Z6 II and Z7 II firmware C1.70, with the Z6 II as the principal target. It is an independent documentation-only study, not a modified firmware release.

| Research question | Best supported result | Boundary |
|---|---|---|
| Firmware identity | Five components per camera; all ten recorded component CRC16 checks and both container checks pass | Authenticity and updater acceptance not independently established |
| Cross-model portability | Bounded function-window similarities; identical 19-row encoder tables | Native addresses, memory and calling contracts differ |
| Startup and memory | Sixteen scatter records per stock image; seven corresponding lengths equal; two table records differ in the Huginn comparison | Physical address space, heap and boot unverified |
| Loader compatibility | API sizes differ despite ABI version 1; post-entry failure policies differ | No loader or host placement selected |
| Native controls and AF | Candidate property, input and tracking routines and comparative gesture sources | Ten complete Hold/Release acceptance requirements unexecuted |
| AF inference | Exact 35,120-byte bird-eye weight-block match in the Huginn reference | No independent inference-performance or accuracy benchmark |
| Encoder | 19/19 rows and 152/152 fields match in the saved comparison | Runtime encoder ABI and actual rates unverified |
| HDMI | Isolated mode acceptance, selection, dispatch and message decoder reconstructed | Physical UHD50p 10-bit N-Log not established |
| Clock recovery | Eight matching ACR pairs per camera; maximum inferred clock 297 MHz in inspected records | Not a physical transmitter maximum |
| Integration | Thirteen historical conflict candidates and 19 shared hook-target candidates identified | No newly confirmed or resolved conflict |
| Planning | 91 feature records, 14 planner tests and five baseline profiles | Not a compiled or runnable combined firmware |
| Recovery | Module fallback and complete firmware recovery are distinct | Ten recovery requirements not independently verified |

## Strength of evidence

The 3,306 HDMI tests concern limited native code sections with synthetic inputs; 3,296 recorded expected/actual comparisons were reconciled and ten branch-target results retain their recorded pass-only scope. The four older HDMI test families were recounted at consolidation, not rerun. The recorded instrumentation divergence in startup tests is evidence about the experimental setup, not evidence that the original camera code fails.

Community source and developer-reported results are attributed separately. Matching bytes, equivalent shape, static control-flow analysis, isolated execution and physical validation are different levels of evidence. A failed search is not proof of absence. Similarity does not establish a right to reuse code.

## Publication scope

This snapshot accounts for the available numbered research evidence and catalogued features. It includes a structural review of 354 reports and targeted cross-report and field-level comparisons. In AP-PUB-001 seven numbered findings were absent and one export record was empty; AP-PUB-002 subsequently recovers their original journal entries. Source excerpts and other unexported evidence are not reproduced. The underlying reports are not fully reproducible from this documentation alone. These limitations apply to the publication, not to the existence of other research records.

The engineering programme remains open. Complete native boot, safe resource ownership, exact physical recovery and independently validated camera behavior remain prerequisites for development decisions. No combined project firmware has been built or flashed. No physical test or installation is authorized by this publication.

[Research overview](README.md) · [Evidence register](findings.md) · [Validation](../validation/README.md) · [References](../UPSTREAM.md)

## Updated decision boundary (v0.6.0)

The subsequent AP-039, AP-049, AP-051, AP-053 and AP-054 reviews refine the earlier conclusions without establishing a combined firmware. The synthetic compiler/linker/objcopy workflow is now validated (16/16 cases and 14/14 checks, reproduced once); the native module format, ABI, permissions and boot remain unverified. The proposed architecture combines native Argus/xioi interfaces with the Z7 II registry and conditional shared SDKs. All 91 planning records have reference matches, 19 decision corrections and seven additional exact references; none is semantically approved. Thirteen historical conflict candidates and ten additional HDMI hypotheses remain open. The HDMI producer and 594 MHz physical capability remain open despite the reconciled 3,306 isolated cases.

Prefer decision-relevant research over repeated broad inventories. Maintain independent plan, isolated-development, firmware-build and flash gates; source rights, exact-model recovery and original protective functions cannot be inferred from offline success. See [decision matrix](../integration/decision-matrix.md), [HDMI plan](../hdmi/development-plan.md) and [subsequent findings](subsequent-findings.md).

## Direct file-based update (v0.7.0)

All 573 journal IDs now exist in the audit evidence; the additional 96 report files support the earlier technical conclusions and reveal the later synthetic development phase. The most important changes are the actual selection of Argus as primary host reference, a verified synthetic 32-byte ABI across two compilers, RX-only synthetic linked artifacts, explicit ownership/quarantine behavior and systematic offline feature selection. These do not resolve native placement, Nikon ABI, physical memory, protection or recovery. A corrected compiler lookup and a corrected integrity bookkeeping failure are part of the recorded experimental history. The 82 older TXT reports missing at that checkpoint have since been supplied in [AP-PUB-003](text-evidence-audit.md); their integrity and inventory are reconciled, with selected substantive checks. Exhaustive semantic verification of all original text and independent test reproduction remain limitations. No own combined Nikon firmware or its QEMU boot is established. See [delta audit](delta-audit.md) and [synthetic development evidence](../validation/synthetic-development.md).

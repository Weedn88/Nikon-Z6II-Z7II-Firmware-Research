# Cross-report consistency review

The saved research corpus contains 354 structured reports (315 JSON, 36 TSV and three Markdown), including 77 files with summary designations. All 364 manifest-listed export hashes were independently recalculated and matched. The seven numbered findings were absent from AP-PUB-001; their original journal entries have subsequently been recovered in AP-PUB-002. The counts in this section describe the earlier export only.

## Explicit validation flags in summary reports

The table counts top-level boolean fields present in the 77 summary-designated files. Repeated catalogue summaries are included and the counts are not independent tests. Missing fields are not treated as false.

| Recorded field | Explicit false | Explicit true |
|---|---:|---:|
| Firmware built | 71 | 0 |
| Flash authorized | 75 | 0 |
| Hardware verified | 8 | 0 |
| Native ABI verified | 10 | 0 |
| Full boot verified | 10 | 0 |
| Recovery verified | 6 | 0 |
| Physical memory budget verified | 1 | 0 |

No contradiction to the stated lack of a completed native implementation was found in these explicit flags. Three summary files explicitly report no native code execution; that does not contradict the separate isolated-execution experiments, which cover specific routines and report families.

The feature catalogue was separately read in full. All 91 IDs are unique, 16/29/33/13 records carry P0/P1/P2/P3 respectively, and the 23/57/11 research-required/source/static classifications agree with the consolidation. No record has a selected implementation, license approval, test-build approval or hardware-verification flag. These classifications are historical evidence categories, not estimates of readiness.

## Additional reconciliation

| Evidence area | Result |
|---|---|
| Original encoder-table comparison | 19/19 rows and 152/152 fields match across the two saved tables |
| Control interface comparison | Eight AP-021 paired windows and two additional AP-024 implementation candidates retain unverified ABIs |
| AF temporary override | Ten requirements, zero executed complete-contract tests |
| Loader review | Three candidates, 14 examined files, 15 targeted sections, 12 mandatory checks; no loader selected |
| Integration audit | 485 examined files; 19 shared hook targets and 41 installation-interface candidates; no confirmed new or resolved conflicts |
| Recovery review | Seven references, 109 documentation files, 80 candidate statements and ten unverified requirements |
| AP-035 validation plan | Seven stages, 43 planned checks; no physical-test authorization |

The summary-level checks establish consistency of recorded evidence. They do not prove every claim contained in each detailed report or replace examination of redacted original source and raw records. In particular, the presence of a candidate reference is not proof of native ABI, reachability, compatibility, license scope or safe execution.

[Report coverage](report-coverage.md) · [Encoder comparison](encoder-comparison.md) · [Native AF contract](af-control-contract.md) · [Validation gates](../validation/gates-and-requirements.md)

All 91 catalogue entries have also been mapped to their recorded research-package references. Eleven cited repository revisions were retrieved and their commit identities matched. See [catalogue](feature-catalogue.md) and [upstream provenance](../UPSTREAM.md). The firmware package and component identities have been reconciled with AP-009; see [original firmware evidence](../memory-map/c170-eg.md).

## Extended review of structured reports

All 315 JSON, 36 TSV and three Markdown reports were read without a parsing failure. Top-level explicit false counts across all structured JSON reports include 71 firmware-built, 82 flash-authorized, 12 full-boot-verified, 14 physical-bandwidth-verified, 10 native-ABI-verified and six recovery-verified fields; none of those fields was true. These are counts of recorded statements, not independent test counts. The 77 summary-file subset above is a different denominator. This review also recalculated the eight paired ACR values and compared the startup records field by field. See [clock evidence](../hdmi/audio-clock.md) and [startup records](../memory-map/startup-records.md).

## Incremental consistency check

[AP-PUB-002](delta-audit.md) separately checks 109 manifest entries and 96 additional report files. It reconciles the 91-record decision matrix with the catalogue, all 40 stored AP-053 test results, the identical archived D01-R5 report arrays and the later explicit validation flags. Isolated development has started; the recorded synthetic artifacts are not Nikon firmware. See [development results](../validation/synthetic-development.md).

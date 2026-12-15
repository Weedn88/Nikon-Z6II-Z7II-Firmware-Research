# Expanded evidence audit — 14 December 2026

This second documentation snapshot is based on the private AP-PUB-001 research export, not merely the terminal excerpts used for v0.1.0. Nikon Z6 II C1.70 is the principal platform; Z7 II C1.70 is both a comparison and a separately examined platform.

## Archive verification

| Item | Result |
|---|---:|
| ZIP entries | 366 |
| Export entries covered by manifest and verified | 364/364 |
| Structured report files | 354 |
| Exported candidate finding records | 463 |
| Distinct valid numbered IDs | 462 |
| Empty record (F-282) | 1 |
| Missing IDs (F-162–F-168) | 7 |
| False-positive parser record (f2 label) | 1 |
| Feature records | 91 |
| Local pinned repository records | 11 |

ZIP integrity and all 364 exported SHA-256 values were checked against the supplied manifest. This checks the exported evidence, not the unexported originals. The export suppresses raw instruction listings, code excerpts and some multiline values; omitted reports and source material were not independently inspected in this publication review. The inventory, manifest and raw export are private, not release assets. A record count is not a count of independent discoveries. Coverage is broader than v0.1.0 but not a claim that every individual assertion has been independently reproduced.

## Additional work after AP-035

| Work package | Recorded evidence | Status |
|---|---|---|
| AP-036 | 91 feature questions plus 26 cross-cutting questions; 480 historical files indexed; 19 proposed packages | Requirements audit, not completion |
| AP-036-R1 | 480/480 historical hashes match; four additional projects, 47 tree entries and 46 text files | Local audit; semantic review incomplete |
| AP-037-R1/R2 | External decompilation index, address hypothesis and MMU/CP15 candidate comparison | Static; runtime mapping unresolved |
| AP-038-R1/R2 | Three loaders, placement intersections, three recovered upstream reports, 19 entry candidates | Static/source review; loader not approved |
| AP-051-R1 | Hook/resource and AF dependency analysis | Candidate conflicts only |
| AP-052-R1 | Recovery evidence and requirements | Physical recovery not established |

AP-036 initially recorded five unresolved reference candidates affecting two features and three distinct report names (AP-036-R1). AP-038-R2 subsequently located all three host reports in the pinned Argus commit and verified their content identity. Their upstream results are not independent local re-executions.

The 43 Z7 II plugin directories included four previously unmapped candidates: afc_feedback → AF_CONFIRM, custom_wide_af → AF_C1_C2, firmware_info → DIAGNOSTICS, framing_grid → GRID_LINES. These are associations to existing requirements, not four newly implemented features.

The QEMU EXPEED inventory has 139 blobs and two submodule entries (141 tree entries). This is a count of the reference revision.

## Traceability

Research package identifiers:
- AP-036
- AP-036-R1
- AP-037-R1
- AP-037-R2
- AP-038-R1
- AP-038-R2
- AP-052-R1
- AP-051-R1
- AP-PUB-001

See the [earlier evidence register](evidence-register.md), [complete feature catalogue](feature-catalogue.md), [research backlog](cross-cutting-questions.md) and [extended technical observations](technical-findings.md).

The recorded 19 firmware inputs remain unchanged in the local audits; 11 repository revisions were checked in the expanded phase. No custom firmware was built, installed or physically validated by this project. The new audits do not increase the count of 3,306 previously recorded passing HDMI cases.
 
The [finding register](findings.md) accounts for all 462 valid numbered IDs. The [report-family coverage](report-coverage.md) records structural inspection of all 354 supplied structured reports and separates this from semantic verification.

## Later archive correction

These counts describe AP-PUB-001 only. The complete journal supplied in [AP-PUB-002](delta-audit.md) contains all F-001–F-573 exactly once, including the seven previously missing export entries and the administrative F-282 checkpoint. No earlier raw report was re-executed. The earlier 462-ID and 354-report denominators remain historical.

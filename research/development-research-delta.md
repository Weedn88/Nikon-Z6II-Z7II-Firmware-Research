# Research findings arising during Z6 II development (D03–D10)

Snapshot: 2026-12-15. This addendum separates additional static investigations and feasibility constraints from own implementation and host test results. It complements the existing [AP research findings](subsequent-findings.md), [native AF contract](af-control-contract.md) and [HDMI development plan](../hdmi/development-plan.md). The earlier chapters and historical counts are not superseded wholesale. Some later work revalidated earlier observations rather than discovering entirely new interfaces. The source basis is the accessible development summaries and contract records, not an exhaustive independent reread of every historical report.

## AF and native control paths (D03-R2–R7)

- Twelve property branch destinations were confirmed across the two original firmware components; a physical button query candidate was statically checked. At that stage zero native property IDs were verified.
- D03-R3 compared 15,014 historical branch candidates with two decoders. D03-R4 cross-checked 44 relevant callsites with three decoders. These are static observations, not executed native calls.
- D03-R5 decoded 216 geometry rows with two methods; D03-R6 found no confirmed geometry-context candidate. Native C1/C2 calibration remains open.
- The later [Z6 II stock QEMU measurements](z6ii-qemu-af-runtime.md) provide the current reference for the guest AF-ON/Fn1 status, property interface and AF-area table. They refine earlier hypotheses rather than validating all AF control paths.

## Upstream and native safety review (D08-PRE)

| Package | Additional evidence | Remaining constraint |
|---|---|---|
| R1 | Isolated upstream deltas: z6iifw_patch 3 commits / 15 changed files; z7ii-extensions 12 commits / 104 changed files; Argus remained pinned | No upstream import approval |
| R2 | 8,192 MMU entries examined, 202 previous MMU words and 22 CP15 anchors revalidated | Live TTBR/MMU/cache state and usable free native memory remain unverified; mixed code/data exclusive-instruction candidates do not prove safe atomics |
| R3 | 26 bounded Z6 II and 7 Z7 II CFGs; 32 hook pairs and 5,300 previous BL candidates revalidated | Reconstructed RAM is not a live read; native hook ownership, ABI and placement unverified |
| R4 | Capture/CFG and telemetry review; 928 host prototype assertions | Equal repeated telemetry samples do not establish native coherent snapshot; PTP literals do not establish executable native PTP dispatcher |
| R5 | 114 AF/AI source contexts and 18 model-blob records examined | External replay metrics not independently repeated; peer ABI and atomicity unverified |
| R6 | 25 menu recipes with 59 parts and 31 source images; 31 best same-ID matches reported for each ROM; 31 original Z7 II matches; 17 PR test methods identified but not run | Image matches do not establish native menu registration or complete localization |

The resulting own safety guards were developed in D08-PRE-R7A/B and are recorded separately in [development and validation](../validation/z6ii-development-d02-d11.md). The observations do not confer license clearance, prove source compatibility or authorize a native upstream import.

## HDMI (D08-R1–R4)

| Package | Additional investigation | Not demonstrated |
|---|---|---|
| R1 | Field 0x254 has counter-like static semantics: two reset, two increment and two threshold sequences; 32 writer candidates | Object identity, units and actual mode/message origin |
| R2 | 18 Z7 II producer slots, four distinct targets; static comparison and conservative prefix search | Z6 II frame producer, genuine 50 distinct processed 10-bit N-Log frames/s |
| R3 | 36 PHY record pairs (72 records), 68 writer instruction observations and ten literal observations revalidated | Active second PHY bank, PLL configuration or physical 594 MHz operation |
| R4 | Bounded EDID/CTA model: 72 synthetic sink cases and twelve link scenarios; four historical SCDC rows revalidated | Live EDID, SCDC bus exchange, reachable scrambling path or actual video output |

The 3,306 historical isolated HDMI cases were not rerun or added to the development method count. Earlier ACR/timing observations remain in their original chapters. The new reviews sharpen the unresolved producer, mode-origin, link and PHY contracts. HDMI_HFR and HDMI_NLOG_HFR were subsequently deferred; this is a project decision, not a proof of hardware impossibility.

## Targeted evidence follow-ups (D10)

D10-PRE-R6B-FIX1 examined 22 local Git blobs, 26 additional source contexts, 16 ROM entry windows and 80 source anchors. It did not establish the native ABI, timestamp contract or allocator. D10-DELTA-1215 added four static callback windows; a bounded local filename search yielded zero PTP and zero SAPP/boot candidates. Neither negative result establishes absence from the firmware or elsewhere. No native recovery or PTP mechanism is thereby validated.

### Experimental RAW12/Open Gate

The native hardware feasibility remains **UNDETERMINED**, not established unsupported. D10-OG1–OG3 reopened the host experiment using the proposed 3840 × 2560 3:2 raster with densely packed 12-bit samples: 14,745,600 bytes per frame before overhead. The geometry calculation and host fixture are not proof that the original firmware can produce those sensor frames.

D10-OG2 classified a historical resource reference as a report, not an authentic original resource export. The bounded search examined 91 archives and 8,433 members, with two errors and six skipped/unsupported cases; no additional authentic resource candidate was established. D10-OG3 added 12 host test methods and reported 140 passing regressions. The combined Open Gate/RAW12 host option remains experimental. Native sensor configuration, frame lifetime, compression, throughput, storage, protection and resource ownership must still be measured. RAW10 remains excluded by project policy.

## Documentation boundary

These findings are relevant to subsequent firmware engineering because they identify which candidate paths remain unresolved and prevent repetition of bounded negative searches or mistaken interpretation of static evidence. They are separate from implementation counts and the later stock QEMU runtime proof. No copied Nikon source, full disassembly, firmware image, raw protocol data, model weights, private paths or executable artifact is distributed. No new native execution or physical measurement was performed for this documentation supplement.

## Additional Open Gate constraints from the VM delta

D07-R5D's filtered sensor-start evidence records zero hits for the tested stock sensor packet, readout row, synchronization-field and stock/expanded-window patterns in the examined resources. This is a bounded negative search, not proof that the necessary data or a viable sensor mode is absent. D07-R5H records two Z6 II resource-handler candidates, 0x103A6C64 and 0x103A485C, with masked-full and entry-guard matches but no verified ABI. These are candidate identification anchors only; their runtime semantics and use for Open Gate remain unproven. The VM audit does not establish a native Open Gate resource or remove the feasibility boundary. The original source reports were not independently re-executed.

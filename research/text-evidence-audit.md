# Text evidence audit (AP-PUB-003)

This follow-up closes the file-availability gap identified in the AP-PUB-002 inventory. It examines the archived original text reports, not a reconstruction from conversation history. It does not publish the raw reports, source excerpts, instruction listings, private paths or execution metadata.

## Transport and inventory checks

All 82 manifest entries are distinct paths. Every file's byte count and SHA-256 match its manifest; ZIP integrity passes. The exact set of paths and sizes agrees with the 82 excluded TXT entries in the AP-PUB-002 inventory. There are 21,579,818 uncompressed text bytes and 392,468 lines. All files decode as UTF-8. There are 77 distinct content hashes. Five duplicate copies arise from the AP-011 package list (one), AP-018 source/build evidence (two), and AP-030 dispatcher/SDK source evidence (two). Duplicate files are not independent experiments.

The original snapshot's report inventory is now represented across 354 structured AP-PUB-001 records, 96 additional AP-PUB-002 reports and 82 AP-PUB-003 text reports: 532 file entries. This is coverage of that snapshot, not an assertion that later development reports are included. The older 354 structured records retain their historical audit status. The original source repositories and binary inputs have not been independently re-executed.

## Package-level evidence coverage

The following inventory accounts for all 82 text files. The content is predominantly excerpts of upstream documents and programs, native disassembly windows, reference searches and source inventories. The referenced chapters preserve the analytical conclusions; this review indexes every file and checks selected substantive source evidence against those conclusions. It does not certify every instruction or every line of third-party source.

| Package | Files | Evidence and destination |
|---|---:|---|
| AP-007 | 2 | AF/input constants and source contexts; [controls](autofocus-controls.md) |
| AP-010 | 2 | Boot source and emulator memory references; [EXPEED](../expeed6/README.md) |
| AP-011 / R1 | 5 | Tool identity and native/reset windows; [technical findings](technical-findings.md) |
| AP-012 | 4 | Native SDK, property and scatter windows; [memory](../memory-map/c170-eg.md) |
| AP-013 | 3 | Handler/property and startup continuation windows; [startup](../memory-map/startup-records.md) |
| AP-014 | 2 | Huginn inventory and source evidence; [memory](../memory-map/c170-eg.md) |
| AP-016 | 4 | Provenance, memory, patch and startup literal references; [memory](../memory-map/c170-eg.md) |
| AP-017 | 2 | Flash partition and host source evidence; [loader](../integration/loader-safety.md) |
| AP-018 | 4 | Video sources and build/test evidence, including two duplicate copies; [video](video-communication.md) |
| AP-019 | 4 | Bitrate, movie function windows, dispatcher and arbitration; [encoder](encoder-comparison.md) |
| AP-020 | 3 | Corrected ARM division window, literals and shared movie SDK; [encoder](encoder-comparison.md) |
| AP-021 | 3 | Control sources, native windows and physical input; [AF contract](af-control-contract.md) |
| AP-022 | 4 | f2 contract, menu, settings and profile persistence; [controls](autofocus-controls.md) |
| AP-023 | 4 | DISP candidate, primary display and risk evidence, source excerpts; [photo/display](photo-display.md) |
| AP-024 | 2 | AF windows and sources; [controls](autofocus-controls.md) |
| AP-025 | 3 | AI benchmarks, model sources and dual-processor source; [controls](autofocus-controls.md) |
| AP-026 | 3 | Photo performance, source and RAW pre-capture evidence; [photo/display](photo-display.md) |
| AP-027 | 1 | Video source evidence; [video](video-communication.md) |
| AP-028 | 2 | Playback/communication sources and primary documentation; [video](video-communication.md) |
| AP-030 | 4 | Dispatcher and SDK source evidence, including two duplicate copies; [integration](../integration/README.md) |
| AP-031 | 3 | License, plugin follow-up and upstream build references; [upstream](../UPSTREAM.md) |
| AP-031-R1 | 1 | HDMI sources; [HDMI](../hdmi/README.md) |
| AP-031-R2 | 3 | Literal disassembly, paired pointer windows and primary sources; [HDMI](../hdmi/README.md) |
| AP-031-R3 | 2 | Dispatch and timing cross-reference windows; [HDMI](../hdmi/README.md) |
| AP-031-R4 | 2 | Configuration and driver argument context; [HDMI](../hdmi/README.md) |
| AP-031-R5 | 1 | Native control-flow windows; [HDMI](../hdmi/README.md) |
| AP-031-R6 | 2 | Driver flow and register cross-references; [HDMI](../hdmi/README.md) |
| AP-031-R7 | 2 | Capability cross-references and PHY/scrambling windows; [HDMI](../hdmi/README.md) |
| AP-036-R1 | 1 | Private upstream source review; [upstream](../UPSTREAM.md) |
| Repository inventories | 4 | File and repository listings; [upstream](../UPSTREAM.md) |
| Total | 82 | |

## Findings refined by direct examination

The older text reports provide more detail than the structured summaries. The accompanying chapter revisions add quantitative AF detection results, display resource/transition limits, photo calibration and merge evidence, distinct wireless link versus application throughput, and emulator model boundaries. All numerical upstream benchmark claims remain attributed to the pinned source documentation; none is a new local benchmark. The archive also independently corroborates the earlier record that the Huginn manifest references an unmatched baseline checksum, and that its embedded module size is 111,088 bytes. See the [technical findings](technical-findings.md).

The recorded native windows support bounded static comparisons. Initial ARM decoding of scatter handlers in AP-012 must not be interpreted as valid instruction semantics; AP-013's Thumb decoding is the corrected analysis. The HDMI windows are evidence for the existing AP-031 findings, not new execution or PHY measurements.

## Remaining limits

The archive-availability gap is closed. An exhaustive semantic audit of all original code and instruction windows, reproduction of every earlier experiment, and real hardware validation are not claimed. The 573 numbered journal headings were reconciled in AP-PUB-002; AP-PUB-003 does not generate new experimental finding numbers. At the AP-PUB-003 snapshot, development documentation ended at D02-R1. Later records are covered by the [development continuation](../validation/z6ii-development-d02-d11.md) and [native module progression](../validation/z6ii-native-module-d11.md). No own QEMU boot, firmware package or physical HDMI result was added by AP-PUB-003 itself. Final publication, history cleanup and privacy review remain separate tasks.

[Previous delta audit](delta-audit.md) · [Report coverage](report-coverage.md) · [Evidence register](evidence-register.md)

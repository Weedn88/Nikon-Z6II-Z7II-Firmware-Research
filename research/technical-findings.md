# Comparative technical findings — extended synthesis

The following observations supplement the initial domain chapters. They distinguish static observations made in this project from community source behaviour and community-reported hardware results. Dates and revisions refer to the recorded baseline, not to the latest upstream state.

## Original firmware and native comparisons

AP-009 extracted five components from each original container. All ten component CRC16 checks and both container CRC16 checks passed. The two TPJ components were byte-identical. Two independently recorded Z6 II native byte/block checks supported the assumed master image base. The study also found 12 unique exact aligned 4 KiB master-page matches and one slave-page match, all at the same file offsets. These counts do not measure total code similarity. Selected allocation/release windows were identical; other routines show model-dependent relocation and differences. AP-012 found 433 matching call contexts across allocation, release, delay, cache invalidation and dynamic label routines. A property setter wrapper and a possible getter wrapper were identified; their full contracts remain unresolved. The initial ARM interpretation of certain scatter handlers was corrected to Thumb; it should not be reused as valid disassembly.

The Huginn comparison found four unchanged components and a modified master, including an embedded Z62M module. Its published baseline checksum did not match the examined stock container; the referenced artifact was not identified in the checked inputs. An apparent overlap with a menu slot was narrowed to a 28-byte zero-filled copy source, weakening any inference of persistent conflict. Neither a static overlap nor a null region proves runtime ownership.

| Recorded module image + BSS | Bytes |
|---|---:|
| Argus reference module | 980,520 |
| xioi reference module | 46,344 |
| Huginn embedded reference module | 530,856 |

These are static image and BSS sizes, not measured peak heap. The three examined Z62M module CRC32 checks passed. ABI compatibility is a separate question.

## Native controls, menus and AF

AP-021/AP-024 compared eight bounded native control/AF windows (96 bytes); instruction-form similarity was reported, with exact byte counts varying by routine. The AF guard matched 96/96; dial refresh and input each 94/96; tracking state 91/96; entry 88/96; cancellation 83/96. These results support candidate mappings, not verified calling conventions. The Z7 II f2 binding table contains five groups of 84 entries. Its values cannot be copied to the Z6 II without validation. The named AF shortcut contract test was not found in the checked local history.

Argus source distinguishes physical and logically generated events and includes AF-ON double-click/hold handling. The Z7 II shortcut defers property changes from an input callback to a GUI update through pending bits. It does not implement the desired temporary override with restoration on release. The Z7 II C1/C2 reference uses geometry profiles with 28-byte rows and two banks, while Z6 II geometry remains open. Argus and Z7 II settings use different persistence mechanisms (dual CRC/sequence records versus temporary files and backup/rename); interruption safety is unverified. Z7 II U-mode extension profiles are a reference, not evidence that native Z6 II mode values are the same.

## AI and the second processor

AP-025 recorded 165 source candidates, 14 model-artifact candidates and 14 slave-source records. Argus documents a fixed-point inference pipeline with NV12 frame conversion; Z7 II provides separate body/head detection and specialized aircraft and vehicle references. AP-026 located an exact contiguous 35,120-byte match between the Huginn embedded module and the pinned bird-eye weight file. Neither of the other two compared weight files matched exactly. This establishes byte provenance for that weight block, not network equivalence, accuracy, inference rate, or permission to redistribute weights.

The Z7 II upstream documentation reported master/slave inference timings of 110.2/35.9 ms in one v0.32.0 experiment (different job counts); a separate v0.33.0 experiment reported dispatch-to-result times of 100.3/38.1 ms. These are community-reported measurements with differing scopes, not our Z6 II benchmarks. The separate slave module/peer architecture needs target-specific memory and IPC validation.

## Photography and displays

Argus source describes a 64-slot Pre-Capture ring with 384 MiB RAW and 160 MiB JPEG budget, whereas the Z7 II source describes a 12-slot ring and 128 MiB limit plus RAW workspace. Accounting definitions are not directly comparable; neither is an independently measured peak. Z7 II reported RAW+JPEG pre-trigger retention and a JPEG example with four pre-trigger and 73 post-trigger files. Argus CAPSEQ test-case rates are not measured exposure cadence.

Z7 II Pixel Shift supports sequences of 4/8/16/32 uncompressed 14-bit NEFs according to source/documentation. Upstream reported 224 NEFs across 14 series and separately reported merge durations around 74 seconds for four-image TIFF and eight minutes for sixteen-image DNG. These are not Z6 II performance predictions. IBIS geometry, image integrity and memory must be checked independently.

A single candidate matched the 24 fixed bytes of the inspected DISP signature in Z6 II. The Z7 II custom LCD page cycle retains a separate native EVF cycle. Native DISP ABI and an independently modifiable EVF remain open. xioi reports prior overlay porting failures (pink pixel blocks, freezes and blocked shutter); source similarity does not eliminate these risks. Battery, focal-length, horizon, histogram, waveform, zebras, screenshots and orientation references are captured in the feature catalogue.

## Video and communication

AP-019 compared thirteen 96-byte video windows with reported instruction-shape similarity. AP-020 located one strong encoder-table candidate with 19 exact rows, 152 equal words and eight matching stock rate anchors. A matching lookup shape is not proof of the complete encoder ABI.

Community reports for Z7 II bitrate changes include 50.11 to 62.45 Mbit/s for 1080p60 movement footage and 120.14 to 131.44 Mbit/s for 4K25. These were standalone upstream measurements, not combined-module or independent local tests. The xioi records describe failure of an isolated static recording-time table change; runtime recording-time handling also involves writer, parent task and UI.

The xioi RAW10 route reduces RAW12 samples by two bits while retaining a 12-bit NEF compression path; it is not established as a native 10-bit sensor readout. Z7 II's reported Open Gate raster of 2058 × 1372 at 25p is an ISP raster, not full sensor resolution. An experimental 8-bit NLOG8 picture control is not native internal 10-bit N-Log. Native internal bit depth, frame completeness, audio timeline and storage throughput remain open.

AP-028 recorded 101 playback/communication source records, including filtered and rotated playback, WLAN, FTP, browser gallery and external AF via USB/PTP. Their source availability is not proof of Z6 II portability. Security, resource usage and simultaneous card access are further constraints.

## Methodological corrections and negative findings

The Capstone distribution version and reported internal version differed (5.0.9 vs 5.0.7); both were recorded instead of treating them as interchangeable. Unicorn 2.1.4 startup tests showed strong instrumentation dependence: 128/128 without memory hooks versus 48/128 with memory hooks in the controlled AP-030 experiment. No complete boot was demonstrated. A synthetic ARM object compiler test passed 2/2; no target linker tests were run in AP-031. AP-034 did not establish a complete target toolchain.

The HDMI work also rejected the hypothesis that a comparison with 30 was a confirmed frame-rate limit, and reassigned several apparent SCDC constants to ordinary offsets. The independently tested selection and dispatch logic is documented in [HDMI research](../hdmi/README.md). Physical link capacity, real 10-bit frame cadence and complete runtime routing remain unknown.

Sources: AP-009 through AP-030 summary reports, AP-031 toolchain audit, AP-035 source review, and numbered findings F-018–F-245 plus later corrections. See [archive audit](archive-audit-2026-12-14.md) for evidence boundaries. No proprietary program text, binary data or executable patch is included.

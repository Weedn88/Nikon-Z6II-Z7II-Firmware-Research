# Z6 II C1.70 — development and validation continuation (D02-R2–D11-R3D)

Snapshot: 2026-12-15. Target: Nikon Z6 II, not a validated Z7 II port. This document fills the gap between the [D01/D02-R1 development record](synthetic-development.md) and the [D11 stock QEMU investigation](../research/z6ii-qemu-af-runtime.md). The [AP-054 decision matrix](../integration/decision-matrix.md) remains the original research and planning baseline. These are own staged implementations and test results, not a release of combined camera firmware.

## Architecture and implementation progression

| Stage | New implementation / design evidence | Boundary |
|---|---|---|
| D02-R2 | Shared hook dispatcher: one dispatcher per slot, multiple observers, at most one override, deterministic ordering, original-handler fallback | Synthetic slots, not native hook installation |
| D02-R3 | Typed property provider, version-bound temporary transactions, foreign-write protection | Native IDs and calling context unresolved at this stage |
| D02-R4 | Bounded input queue, serialized control-task model, one temporary transaction, overflow inhibition | No native event suppression |
| D02-R5/R6 | Common menu SDK, German/English, validated edit sessions; versioned settings with schema hash, digest, generation and alternating files | Host filesystem, no verified native menu or persistence |
| D02-R7 | Shared SDK runtime; stored AF-ON assignment changes behaviour across model restart | 108 recorded SDK methods in that scope |
| D03-R1 | Hold/Release with physical-state reconciliation, lost-release cancellation and context change handling | 118 methods in the then-current SDK/AF scope; no native AF activation |
| D03-R2–R7 | Native AF/property/geometry investigations | See [research delta](../research/development-research-delta.md) |
| D04 | Common AF provider, fixed-point/INT8 inference and Q31 requantization, normalized regions, association/reacquisition, bounded activation arena | Offline inference and models; no sensor/lens loop or native peer execution |
| D05 | LCD/EVF routing, leased display frames, histogram/waveform/zebra, rotation, grid, horizon, DISP profiles, luma preview and metadata; pre-capture and pixel-shift planning | No native display, frame acquisition, IBIS movement or physical capture |
| D06 | Immutable frame data, format adapters, memory pool, CPU/device views, cache/DMA contracts, exclusive video session, rational timestamps, dual-processor resource model and AF mailbox | Simulated ownership; not measured native memory or bandwidth |
| D07 | RAW12 samples, asynchronous compression contract, recording/segment plan, Bayer geometry, PCM timeline, throughput and 3:2 CFA-phase handling, slow-shutter CFR/VFR | No native codec, ZRV writer, sensor stream or card I/O |
| D08-PRE-R7A/B | Safety guards: serialized capture release, read-only configuration preview, GUI observation, brokered waveform, exact peer identity, no unproved telemetry coherence, text menu fallback | Host safeguards; native upstream integration not approved |
| D09 | Native-readiness reconciliation: 91 records, 56 contracts, 83 verified contract source references, 191 historical reports; 20 archives / 967 payloads reported checked | No new tests or native feature acceptance |

### D04 quantitative evidence

The recorded offline model review covered 51 layers, 94,932 weights, 2,607 bias values and 7,821 channel test vectors. D04-R4 cross-checked 18 full offline inferences, reporting 306 layer comparisons and 2,559,276 values per comparison level. D04-R7 records a 62,208-byte sequential INT8 activation arena in the examined reference path and 13 arena test methods, with residual lifetimes accounted for. These results establish neither total deployment memory nor free native RAM, detection quality, sensor latency or lens performance. Model weights and implementation source are not included.

## D10 staged implementation delta

D10 added concrete host implementations and evidence to the historical development tree. A new test identity is counted once; repeated regressions are not independent feature tests. The final candidate is staged, not promoted.

| Package | Deliverable | New methods |
|---|---|---:|
| R1 | Versioned host interface, ABI/capability checks, deny unknown native backend | 32 |
| R2 | Memory and leases, alias/DMA/cache rules, quarantine | 33 |
| R3A | Hook/property/input adapters, ownership, original-handler fallback, rollback | 21 |
| R3B-FIX3 | Common menu/settings session, diagnostics, video metadata handoff; earlier failed attempts superseded | 25 |
| R4A | Source context export, not an implementation or new test family | 0 |
| R4B1 | AF-ON/Fn1 Hold/Release and temporary property restoration | 17 |
| R4B2A | Subject binding, confirmation and bounded reacquisition | 22 |
| R4B2B | Model catalogue and synthetic EXPEED job scheduling | 25 |
| R4C1 | Display sessions, LCD orientation, grid and horizon | 25 |
| R4C2 | Histogram, waveform, zebra and signal parameters | 25 |
| R4D1 | Pre-capture, half-press and cancellation for JPEG/RAW | 20 |
| R4D2 | Pixel-shift sequence and EXIF rotation intent | 23 |
| R4E1 | Video duration/bitrate and segmentation plan | 26 |
| R4E2 | RAW12 session and private tagged zlib test codec; not Nikon RAW compression | 27 |
| OG3 | Experimental RAW12/Open Gate combination in host model | 12 |
| R4E3 | PCM, MOV synchronization plan, logical dual recording | 25 |
| R4E4 | Slow-shutter timing for processed frames | 23 |
| R5A1 | f2/g2, Fn buttons, joystick and gesture profiles | 27 |
| R5A2 | Additional buttons, lens controls, dials, ISO double-click | 33 |
| R5A3 | i menu, U1/U2/U3, reversible Recall Shooting, German/English | 28 |
| R5B1 | C1/C2 fields, AF confirmation and symbolic Z8-style UI | 38 |
| R5B2 | Bird/aircraft/vehicle/people/low-light class selection using fixture outputs | 31 |
| R5B3 | Starlight luma preview, not increased sensor sensitivity | 23 |
| R5C1 | Trap focus and single symbolic release intent | 29 |
| R5C2 | Battery, focal length and focus-distance metadata | 31 |
| R5C3 | Composition reference and PPM screenshot from supplied display frames | 32 |
| R5D | RGB8 colour processing, burst planning, merge of already registered images, symbolic shutter sound | 44 |
| R5E | N-Log evidence check, experimental 8-bit luma log (not Nikon N-Log), video rotation, storage trace | 46 |
| R5F | Playback filtering/catalogue and rotation of decoded previews | 38 |
| R5G | WLAN/web gallery/FTP/USB-PTP/USB-AF with mock transport | 54 |
| R6 | Resource coordinator, protection/abort/quarantine model; global integration remains partial | 55 |
| R7A | Build/recovery evidence and ten unresolved recovery requirements | 26 |
| R7B | Fresh reproducible rebuild of synthetic ABI test artifacts | 15 |
| R8 | Final regression and candidate export, not new methods | 0 |
| **Total** | **New D10 test identities** | **931** |

### Cross-feature decisions

- A temporary AF override captures the previous state once, handles repeated presses and missing releases, and restores only state it still owns. Menu/profile changes, ambiguous writes and failed cleanup must not overwrite newly selected camera settings. Native AF fallback and the actual native call context remain to be verified.
- A common owner arbitrates work, memory and bus budgets. Fresh protection data is required; stale or unknown state denies the operation. Failed cleanup quarantines the affected resources rather than declaring them available. This is a trusted serialized host model, not native atomicity or measured thermal protection.
- Frame providers, codecs, muxing, display, sensor and storage services must remain distinguishable. Metadata or decoded-frame processing is not a native encoder, native RAW codec, actual MOV writer, physical pre-capture or real card throughput.
- RAW10 is excluded by project policy. HDMI_HFR and HDMI_NLOG_HFR are deferred, not proved impossible. RAW12/Open Gate is retained as an experimental host option; native feasibility is undetermined. See the [research delta](../research/development-research-delta.md).
- Recovery evidence and native installation authorization are distinct. A logical bypass or safe model rollback does not establish SAPP recovery. SAPP is a separate release requirement; it does not prevent RAM-only development or stock QEMU measurements. No permanent hardware flash is authorized.

## Validation reconciliation

| Recorded stage | Result | Interpretation |
|---|---:|---|
| D05-R8 | 424 methods | Historical test inventory |
| D06-R7 | 613 methods | Historical test inventory |
| D07-R8 | 846 methods | Historical test inventory |
| D08-PRE-R7A/B | 882 methods | 846 earlier plus 36 new safety methods; repeat B not additional |
| D09-R8 | 939 historical methods; 926 revalidated | Across separate phases; 13 arena methods retained but not rerun in D09 |
| D10-R8 | 1,870/1,870 distinct methods revalidated in 72 suites | 939 historical + 931 new, including the 13 arena methods |
| D11-R3C | 56 C methods in its own scope | 26 core + 30 new port methods; separate from D10 |

D10-R8 records 574 candidate files, 90 directories and 95 delta files relative to the 479-file Checkpoint 018 baseline. Thirty-six archives were referenced. The active development tree remained unchanged. All 91 original work orders were accounted for; 86 are recorded as reviewed host work orders, two HDMI targets deferred, RAW10 excluded, Open Gate experimental, and one additional native resource dependency unverified. These are not 91 completed native features. The 13 historical and six matrix conflict candidates remain open. R7B records seven matching synthetic artifacts and 84 ABI test executions; do not add those executions to the distinct method total. Global resource coordination, native placement, ABI, dispatch, protection, PTP, source-rights clearance and physical recovery remain open.

## D11 isolated ARM32 AF port before stock runtime research

| Package | Result |
|---|---|
| R3A-VM-FIX1 | 26 C cases, repeatable ARM32 builds, non-executable stack; isolated AF core |
| R3B-FIX1 | Same 26 cases, 52 Unicorn executions across two builds; integer-only compiler correction after invalid-instruction replay |
| R3C | 30 new port cases plus 26 core regressions; 60 new and 26 regression Unicorn executions; reproducible ARM32 build; 584 candidate files |
| R3D | Prepared stock firmware QEMU trace kit; execution and mapping still pending at that stage |

The R3B replay correction used soft-float and disabled implicit vectorization/FPU code generation for the integer-only test guest. This is a reproducibility constraint for the isolated replay, not an EXPEED hardware requirement.

The C/ARM32 port separates the Hold/Release state machine from a versioned backend map, checks mapping aliases, edge validity, overlapping buttons, revision/ownership conflicts, failed reads, uncertain writes, protection loss and stale release. A 3D-tracking value is allowed only with an explicit backend capability; the tested capability was a synthetic fixture. R3C recorded zero native Nikon property IDs verified at the time. The later [stock QEMU runtime findings](../research/z6ii-qemu-af-runtime.md) provide real guest status bits and selected native property observations, not a completed native backend. Reuse this port and integrate the measured mapping rather than starting a new state machine.

The accumulated distinct inventory is 1,926 (1,870 + 56), not a claim that all 1,926 ran together. R3C itself executed 56 host C methods and 86 Unicorn cases. The earlier 52 R3B executions and the AP HDMI count are not added to this inventory. No modified camera image or own payload execution inside the stock EXPEED guest is established at R3C/R3D.

## Evidence integrity and limits

Three private source exports were inspected and their internal SHA-256 manifests checked again for this documentation supplement: the D02–D09 handoff (291 entries), D10-R8 final integration export (112 entries), D11-R3C ARM32 evidence export (55 entries). All 458 listed payload hashes matched. The test results are recorded historical executions, not a new experimental rerun. No current live VM inspection or exhaustive review of every older report is claimed.

This documentation does not distribute source, Nikon instructions, binary images, patches, model weights, raw logs or private machine paths. The actual implementations remain in the private development environment. The next development task is native integration against the measured stock interfaces and verification of safe execution context, native readback, tracking activation, ownership and recovery boundaries. No new firmware is built or released by this documentation change.

## VM delta follow-up (2026-12-15 16:15 CET)

The VM audit also identifies a separate, unpromoted D10-PRE capture/storage branch not to be added to D10-R8 totals without identity reconciliation. The asynchronous RAW/JPEG candidate recorded 41 new host methods, 192 reservation scenarios and 768 prefix checks. R4 added 32 runtime methods (171 total in its scope), R5 added 40 storage coordination methods (211 total, plus 405 route-capacity comparison cases), and R6A added 28 handoff methods (239 total: 98 historical plus 141 new in that branch). The selected summary members match their archive manifests. The branch models serialized capture-to-storage ownership, draining, cancellation, stale publication and media changes. Late first notices, native memory-pool ownership, durable DCF publication, real dual-card atomicity and native partial-write recovery remain unverified. R6B-FIX1 added static evidence, not new methods. No automatic promotion is established.

For the subsequent Nikon-specific AF backend, first recorded own RAM-module/native-getter execution and prepared write probe, see [D11-R3M–R3Q](z6ii-native-module-d11.md). The earlier D11-R3C result above is a historical milestone, not the latest status.

## Historical D09 review — evidence retained for integration planning

The VM audit's D09-R8 summary reconciles 926 revalidated methods across separate phases, with 13 retained arena methods not repeated in D09; D10-R8 subsequently reran the full 1,870-method inventory. D09 added zero new methods. Its 91-record host classification is historical: 35 relevant host components, 40 partial/shared, 8 foundation/partial, 3 no direct component in that map, 2 blocked by native resource evidence, 2 deferred, and 1 excluded by policy. It is not the final D10 implementation classification. D09-R3 revalidated 62 ROM menu descriptors and reran 83 host control tests; D09-R4 verified 13 initial scatter-copy AF slots and reran 99 host AF tests. Neither proves native menu registration or live hook-slot ownership. In particular, a 60 Hz FDSV reference does not establish a complete native AF-loop cadence. The D09-R5/R6 host photo/display and video suites (283 and 317 methods) are included within the historical inventory, not additional methods. D09-R7 reviewed 74 pinned Git blobs; its 104 related host methods were not rerun in that phase. No new native interface is inferred from these reviews.

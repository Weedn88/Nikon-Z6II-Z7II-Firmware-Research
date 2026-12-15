# Autofocus, AI, controls and native menus

The primary usability objective is to extend the Z6 II camera controls without replacing normal native behaviour. AP-007 and AP-021 through AP-025 investigated physical/logical events, settings and property access, native menu layouts, AF control candidates and inference references.

## Temporary AF-area override

A particularly important distinction emerged in the source review (AP-035): the examined Z7 II AF-area-shortcut module requests a configured AF-area selection in the GUI context. It does not implement a general press-and-hold override with exact restoration on release. Argus contains native Z6 II button-state polling and rising/falling-edge handling for AF-ON and the half-pressed shutter release. These provide useful reference mechanisms, not a validated combined implementation.

The desired behaviour is a stateful override: capture the original AF-area state once, apply the temporary area only while held, restore once on release, preserve native AF activation as configured, and define cancellation on profile or camera-mode changes and missing release events. Repeated press notifications must not replace the original saved state. Concurrent requests and failed property operations require explicit arbitration. AP-033 recorded ten requirements for this behaviour; none was executed as an integrated native feature.

## Focus and tracking research

| Topic | Evidence and limitation |
|---|---|
| C1/C2 custom wide-area AF | Relevant upstream source exists; Z6 II sensor geometry and field mapping unresolved |
| AF-C feedback | Native focus-status meaning remains to be validated |
| Subject tracking and reacquisition | Reference logic exists; complete native focus pipeline and state transitions not confirmed |
| Z8-style AF display | Argus reference available; overlay resource limits and AF-ON gesture interactions require validation |
| Trap focus | Source candidate; focus and shutter-ownership interaction unverified |
| AI model management | Reference models and inference source inventoried; weights not distributed, comparative accuracy and runtime not established |
| Bird, aircraft, vehicle and people detection | Investigate model preprocessing, output semantics and native AF integration separately |
| Low-light AF | Distinguish exposure/display assistance from native focus improvements |
| Dual-processor inference | Z7 II peer and slave-loader source references; Z6 II IPC and memory behaviour unresolved |

## Controls and settings

The f2 photo controls and Z7 II menu implementation provide reference material. The g2 movie control structure, Fn1/Fn2, joystick, lens buttons, record/playback/delete controls, and multiple gesture/dial combinations require a native event map. Separate physical button state from dispatched actions and GUI-task callbacks. The original bindings must retain a fallback when an extension is disabled or fails.

Recall Shooting requires an explicit snapshot and restoration contract. U1/U2/U3, the i menu, custom menu entries and German text resources require verified property values, text IDs, character sets and persistence rules. AP-022 did not establish the full native profile storage semantics; keyword absence for lens buttons does not establish impossibility.

The AP-030 plugin inventory included four unmapped entries: afc_feedback, custom_wide_af, firmware_info and framing_grid. The proposed mappings are AF-C confirmation, C1/C2, diagnostics and grid display respectively; review implementation semantics before adopting these mappings.

[Native control comparison and temporary AF-area contract](af-control-contract.md) distinguishes matching static windows from ten unexecuted Hold/Release acceptance requirements.

## Later localization and input review

AP-039-R1 adds ten native-interface requirements without validating a complete call contract; see [AF control contract](af-control-contract.md). AP-049-R2 identified xioi menu_locale.h as a native language resource architecture with 36 language slots, text/offset tables, character attributes and font-resource handling. This is not evidence of 36 complete translations or a complete German localization. Combine a common menu SDK with native resource handling; independently validate text lengths, glyph availability, profile persistence and native fallbacks.

## Additional benchmark evidence from AP-PUB-003

The AP-025 text evidence contains selected excerpts from pinned upstream documentation and test sources. The following are external results, not tests performed on this project's Z6 II.

| Reference | Recorded result | Scope |
|---|---|---|
| Z7 II aircraft detector v0.30.0 validation | 4,748 positive, 6,163 negative frames; 38.16% box recall, 45.49% centre hit, 4.98% false-positive rate, AP50 50.74% | Single-frame detector, 384 × 256 grayscale, eight-pixel stride, Q9 threshold −495; box IoU ≥ 0.50 |
| Z7 II aircraft held-out size analysis | 0 qualifying boxes among 117 frames with longest box edge below eight pixels; 42.82% recall among 3,975 frames with edge at least 16 pixels | Different subsets of held-out test; not lens AF performance |
| Z7 II aircraft dual-processor replay | 16 detections in 30 matched frame/region cases, identical detections and coordinates between processors | Upstream ARM replay; physical aircraft offload still pending in the cited revision |
| Z7 II earlier single-stage bird-head detector | 755 correct localizations in 1,447 held-out CUB images, 489 incorrect accepted localizations; 34 false boxes in 823 bird-free FBD frames | Earlier detector revision; not the later two-stage model |
| Z7 II enhanced people detection | 256 USB-replayed frames; face/head boxes 205→221, correct eye pairs 171→180, incorrect eye boxes unchanged at 14; 32 background crops remained clear | USB replay, not live lens focus validation |
| Z6 II AF Models bird-eye / low-light report excerpts | IoU25 recall fields 68.1% (681 hits) and 49.2% (492 hits), respectively | Partial report excerpts, not a controlled comparison establishing low-light efficacy |

The Z6 II AF Models README describes a 144 × 96 × 3 INT8 input, 17 layers, 35,120-byte weight representation and approximately 3.34 million MACs. A training-script comment reports 77–80 ms but is not a benchmark log with verified measurement conditions; the README and script comment also name different Cortex implementations. These should not be treated as an established target CPU timing. A teacher model's reported AP50 of 96.83% is not the accuracy of the embedded student. The Argus AF replay source separately contains assertions for a 21-layer INT8 forward pass and 1,296 exact comparisons, plus live-view injection and overlay checks; assertion text does not prove execution in this project.

The Z7 II bird offload documentation specifies minimum capture intervals of 32 ms in search/reacquisition and 65 ms during valid tracking. These are scheduling settings, not measured autofocus update rates. In its earlier 75-request/507-request main/slave comparison, first-box source-frame latency was 182/113 ms, but elapsed time from the first eligible live-view job was 1.892/6.202 s. Thus shorter inference latency is not proof of shorter startup acquisition or faster lens focusing. Different model architectures, dataset splits, IoU thresholds and scheduling conditions must remain separate.

Evidence: AP-025 ai_benchmark_evidence and dual_expeed_sources; upstream docs/aircraft-af.md, docs/bird-af.md, docs/enhanced-face-detection.md and the AF Models README and report excerpts. See [pinned revisions](../UPSTREAM.md) and [text audit](text-evidence-audit.md).

## Z6 II runtime continuation (D11-R3E–R3L)

[Linux QEMU runtime AF study](z6ii-qemu-af-runtime.md) adds Z6 II C1.70-specific observations of native property access, the nine-record AF selection table and unique AF-ON status-bit mapping with an independent Fn1 control. The original guest is running in QEMU; the complete temporary override, tracking activation and physical AF are not validated. The earlier source-only and static classifications remain historical rather than current limits on all Z6 II research.

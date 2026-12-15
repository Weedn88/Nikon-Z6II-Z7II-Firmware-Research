# Open research and proposed second phase

The HDMI investigation temporarily expanded the first research phase. At the AP-030 checkpoint, 21 records explicitly required research. Two HDMI objectives were then added. AP-032–AP-035 audited regression evidence, planned implementations and validated a configuration planner, without resolving all earlier scientific or native-interface questions.

| Priority | Explicit outstanding topics |
|---|---|
| P0 (9) | BUILD_SYSTEM, EMULATION, FRAME_SDK, HOOK_SDK, INPUT_SDK, LICENSE, RECOVERY, THERMAL, TOOLCHAIN |
| P1 (9) | AF_C1_C2, AF_CONFIRM, FN_BUTTONS, G2_CONTROLS, GERMAN_UI, JOYSTICK, RECALL_SHOOTING, HDMI_HFR, HDMI_NLOG_HFR |
| P2 (5) | FOCUS_DISTANCE, LENS_BUTTONS, NLOG_NATIVE, OTHER_BUTTONS, PORTRAIT_EVF |

The remaining 68 catalogue entries also require evidence-specific review before implementation selection. In particular, source evidence must not be equated with native Z6 II compatibility.

## Proposed work packages

| Package | Focus |
|---|---|
| AP-036 | Research-gap audit across the complete 91-record catalogue |
| AP-037 | EXPEED architecture, memory, cache, DMA and startup |
| AP-038 | Host, loader, module format, ABI and failure semantics |
| AP-039 | Physical/logical input events and property interfaces |
| AP-040 | Temporary AF-area override and AF-ON behaviour |
| AP-041 | AF-C feedback, C1/C2 geometry and tracking |
| AP-042 | AI-model integration and dual-processor resources |
| AP-043 | Full custom controls, gestures and lens controls |
| AP-044 | Menu, Recall Shooting, profiles, German text |
| AP-045 | Pre-Capture and burst pipeline |
| AP-046 | Pixel Shift and Pixel Merge |
| AP-047 | LCD, EVF and frame analysis |
| AP-048 | Internal video pipeline, N-Log, RAW and encoder |
| AP-049 | HDMI pipeline, link negotiation and physical feasibility |
| AP-050 | Storage, communications and playback |
| AP-051 | Resource ownership and module conflicts |
| AP-052 | Emulation, recovery and protection paths |
| AP-053 | Target toolchain and synthetic validation |
| AP-054 | Research consolidation and implementation selection |

These package numbers are a proposed order, not completed work. Where later tests require earlier toolchain or safety work, dependencies may change the sequence. A research conclusion may be negative or identify a hardware-only question. The absence of a full answer does not justify unbounded repeated candidate scanning.

No firmware is distributed or approved for installation.

## Expanded backlog (AP-036)

The exported backlog contains [91 feature questions](research/feature-catalogue.md) and [26 cross-cutting questions](research/cross-cutting-questions.md). Later AP-037/038/051/052 research narrowed selected questions without changing the historical catalogue states or authorizing development. See [archive audit](research/archive-audit-2026-12-14.md).

## Consolidated development proposal (AP-054-R3)

The later reviews AP-039-R1, AP-051-R2, AP-053-R1/R2, AP-049-R1–R3 and AP-054-R1–R3 narrow the earlier programme. The complete [decision matrix](integration/decision-matrix.md) is a proposal, not a set of approved implementations. Broad inventory work is deferred in favour of resolving questions that affect source selection, safety or integration. The 117 individual and cross-cutting questions remain recorded; the historical priorities and catalogue states are unchanged.

| Stage | Proposed focus |
|---|---|
| D01 | Select host placement and ABI; reproducible build infrastructure |
| D02 | Registry, hook, property, input, menu and settings contracts |
| D03 | AF-ON, temporary area override, f2, C1/C2 and controls |
| D04 | Detection, tracking and reacquisition; resource budgets |
| D05 | Display and photo capture with required frame services |
| D06 | Shared frame and video ownership, DMA and lifetime |
| D07 | Internal RAW, Open Gate, N-Log, bitrate and duration |
| D08 | [HDMI feasibility and HFR development](hdmi/development-plan.md), feasibility research may proceed in parallel with D01/D02 |
| D09 | Playback, communication and supplementary features |
| D10 | Configurable build profiles, regression, protection and recovery |

The order is a proposal; a required SDK must be ready before its consumer. Approval of the plan, permission to develop in isolation, approval to build a camera firmware image and approval to flash are separate decisions. HDMI and dual-processor expansion remain conditional branches, not universal runtime requirements. No approval is implied by this roadmap.

## Recorded development checkpoint (AP-PUB-002)

D01-R1 records approval of the integration and HDMI planning documents and isolated development. D01-R2 chooses Argus as the primary native host reference; xioi and Z7 II remain complementary references. Both native placement candidates are still blocked. D01-R3/R3-R1 validates a synthetic ABI after a corrected compiler lookup; D01-R4 validates a memory model, D01-R5/R5-R1 validates the synthetic build contract after a corrected bookkeeping failure, and D01-R6/R7 validate the synthetic loader and transaction foundation. The seven synthetic D01 steps are complete, but the native foundation is not complete.

D02-R1 validates the offline feature registry (all 91 single and 4,095 pair requests, no runtime compatibility approvals). The next recorded step is D02-R2, shared hook management. This is a progress checkpoint, not a change to the original priority catalogue. Future integration, actual firmware building and QEMU validation require separate evidence and authorizations. See [synthetic development results](validation/synthetic-development.md) and [file-based audit](research/delta-audit.md).

## Historical Z6 II development continuation (VM audit, 2026-12-15 16:15 CET)

The D02-R2 next step above is historical. Subsequent implementation and validation through D11-R3D is recorded in [development evidence](validation/z6ii-development-d02-d11.md); stock guest input and AF interfaces are recorded in [runtime research](research/z6ii-qemu-af-runtime.md). The latest audited candidate is D11-R3Q, as described in [native module progression](validation/z6ii-native-module-d11.md).

The next recorded experiment is the prepared reversible native AF-area write/readback test in a disposable QEMU guest (601 → 602 → 601, subject to matching baseline and intermediate state). It is not yet a passing native write test. Then establish native task context, exclusion and revision ownership; verify focus/area/submode readback and native tracking activation; integrate the existing AF state machine with preserved native fallback; and validate the combined RAM module before any own modified-image QEMU boot experiment. Native placement, initialization, resource ownership, original protection and file-level reuse rights remain independent requirements. Hardware installation is a separate release decision requiring physically verified recovery. This continuation does not change the original feature priorities or authorize a physical flash. No new development test was run for this documentation change.

## Latest reconstruction checkpoint (2026-12-15 16:42 CET)

The [reconstruction specification](development/README.md) incorporates the R3S hold-probe and R3V task-probe contracts. R3V reports prior QEMU native write confirmed, but the reconstruction export lacks the full raw trace and exact readbacks; do not treat it as independently verified. The recorded next experiment is QEMU_TKERNEL_TASK_AFON_FN1_HOLD_RELEASE. R3V is staged, not promoted or live-tested in this export. The earlier R3Q next step above is historical. Continue from the existing task/hold probes rather than repeating model implementation; verify native scheduling, revision ownership and real tracking independently. No physical deployment approval.

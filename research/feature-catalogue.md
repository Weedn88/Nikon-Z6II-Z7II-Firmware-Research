# Complete feature and infrastructure catalogue

All 91 IDs from the supplied FEATURE_MATRIX snapshot, with recorded priority, evidence classification and concise English rendering of the next investigation. R = RESEARCH_REQUIRED (23), S = SOURCE_EVIDENCE (57), T = STATIC_EVIDENCE (11). These are not completion or hardware-validation grades. The build planner has already been validated separately, despite the historical BUILD_SYSTEM research classification. No implementation or flash is approved.

| ID | Priority | Evidence | Next investigation | Catalogue research references |
|---|---|---|---|---|
| LICENSE | P0 | R | File-level permissions and provenance | AP-031, AP-032, AP-033 |
| TOOLCHAIN | P0 | R | Reproducible compiler, linker and target ABI | AP-011, AP-031, AP-032, AP-033 |
| EMULATION | P0 | R | Instrumentation divergence and boot model | AP-013, AP-032, AP-029, AP-031, AP-033 |
| MEMORY_MAP | P0 | T | Physical boundaries and memory ownership | AP-010, AP-016, AP-029, AP-033 |
| RECOVERY | P0 | R | Recovery prerequisites | AP-029, AP-032, AP-033 |
| HOST | P0 | T | Compare and reproduce native host variants | AP-004, AP-017, AP-029, AP-033 |
| HOOK_SDK | P0 | R | Ownership and rollback | AP-017, AP-019, AP-030, AP-033 |
| PROPERTY_SDK | P0 | T | Native IDs, ABI and task context | AP-013, AP-021, AP-030, AP-033 |
| INPUT_SDK | P0 | R | Separate physical and logical events | AP-021, AP-030, AP-033 |
| MENU_SDK | P0 | T | Row IDs, text slots and callbacks | AP-006, AP-022, AP-030, AP-033 |
| SETTINGS_SDK | P0 | T | Format, migration and power-loss tests | AP-022, AP-030, AP-033 |
| DIAGNOSTICS | P0 | S | Startup diagnostics and logging | AP-017, AP-030, AP-028, AP-031, AP-033 |
| BUILD_SYSTEM | P0 | R | Planner validated; build integration remains open | AP-034, AP-032, AP-033 |
| VIDEO_SDK | P0 | T | Record, mux and timing ownership | AP-019, AP-020, AP-030, AP-033 |
| FRAME_SDK | P0 | R | Buffer, cache, DMA and lifetime | AP-018, AP-027, AP-029, AP-030, AP-033 |
| THERMAL | P0 | R | Identify and preserve protection paths | AP-018, AP-029, AP-033 |
| F2_CONTROLS | P1 | S | Five native initializers and 420 mappings | AP-021, AP-022, AP-033 |
| G2_CONTROLS | P1 | R | Locate native video control structure | AP-021, AP-022, AP-033 |
| FN_BUTTONS | P1 | R | Property values and gestures | AP-021, AP-022, AP-033 |
| AFON_CONTROLS | P1 | S | Ownership and native AF behaviour | AP-021, AP-033 |
| JOYSTICK | P1 | R | Native events and assignments | AP-021, AP-033 |
| OTHER_BUTTONS | P2 | R | Record, playback and delete controls | AP-021, AP-033 |
| LENS_BUTTONS | P2 | R | L-Fn and L-Fn2 events | AP-022, AP-033 |
| DIAL_CONTROLS | P1 | T | Native parameters and callbacks | AP-021, AP-033 |
| KEY_GESTURES | P1 | S | Hold/release and restore semantics | AP-021, AP-028, AP-033 |
| ISO_DOUBLE | P2 | S | Physical ISO bit and timing | AP-021, AP-033 |
| I_MENU | P1 | T | Native clients and resources | AP-021, AP-022, AP-033 |
| USER_U123 | P1 | S | Mode values, save, reset and restore | AP-022, AP-033 |
| RECALL_SHOOTING | P1 | R | Property snapshot and safe return | AP-021, AP-022, AP-033 |
| GERMAN_UI | P1 | R | Fonts, text resources and locale | AP-022, AP-033 |
| AF_AREA_SHORTCUT | P1 | S | Temporary override, release and restoration | AP-021, AP-024, AP-033 |
| AF_C1_C2 | P1 | R | Sensor geometry and profiles | AP-007, AP-024, AP-031, AP-033 |
| AF_CONFIRM | P1 | R | Native focus status | AP-024, AP-031, AP-033 |
| AF_TRACKING | P1 | T | Complete tracking state machine | AP-021, AP-024, AP-033 |
| AF_REACQUIRE | P1 | S | Matching, bounds and native structures | AP-024, AP-033 |
| AF_Z8_UI | P1 | S | AF-ON and Pre-Capture conflicts | AP-021, AP-033 |
| AF_MODELS | P1 | S | Format, accuracy, workspace and latency | AP-025, AP-031, AP-033 |
| AF_BIRD | P1 | S | Bird-body, head and eye detection | AP-025, AP-033 |
| AF_AIRCRAFT | P1 | S | Live frames and native AF | AP-025, AP-033 |
| AF_VEHICLE | P1 | S | Detector and native AF integration | AP-025, AP-033 |
| AF_PEOPLE | P2 | S | Native people AF and head detector | AP-025, AP-033 |
| AF_LOW_LIGHT | P2 | S | Common holdout dataset evaluation | AP-025, AP-033 |
| TRAP_FOCUS | P2 | S | Focus ABI, shutter and abort | AP-024, AP-033 |
| DUAL_EXPEED | P2 | S | Slave memory, IPC and original workloads | AP-025, AP-029, AP-033 |
| CUSTOM_DISP | P1 | T | Candidate ABI and property mapping | AP-023, AP-033 |
| PORTRAIT_LCD | P1 | S | Native portrait and touch | AP-023, AP-033 |
| PORTRAIT_EVF | P2 | R | Separate EVF pipeline | AP-023, AP-033 |
| BATTERY_PERCENT | P1 | S | Battery snapshot and renderer | AP-023, AP-033 |
| FOCAL_LENGTH | P2 | S | Native lens source | AP-023, AP-033 |
| FOCUS_DISTANCE | P2 | R | Lens compatibility | AP-023, AP-033 |
| HORIZON | P2 | S | LCD/EVF geometry and switching | AP-023, AP-033 |
| GRID_LINES | P2 | S | Styles and native resources | AP-023, AP-031, AP-033 |
| HISTOGRAM | P2 | S | Renderer and nested GUI calls | AP-023, AP-033 |
| WAVEFORM | P2 | S | Uncached frame spans and sampling | AP-023, AP-033 |
| ZEBRAS | P2 | S | Photo LCD/EVF highlight renderer | AP-023, AP-033 |
| COMPOSITION | P3 | S | Overlay and reference lifetime | AP-023, AP-028, AP-033 |
| STARLIGHT | P1 | S | RGB table and native fallback | AP-023, AP-033 |
| SCREENSHOT | P3 | S | LCD/EVF buffers and ownership | AP-023, AP-028, AP-033 |
| FLEXIBLE_COLOR | P2 | S | Picture Control integration | AP-023, AP-033 |
| PRECAP_JPEG | P2 | S | Ring and triggers | AP-026, AP-033 |
| PRECAP_RAW | P3 | S | Pre-trigger NEF and dual-card routing | AP-026, AP-033 |
| BURST | P2 | S | CAPSEQ and real exposure timing | AP-026, AP-033 |
| PIXEL_SHIFT | P2 | S | Sensor geometry and IBIS | AP-026, AP-033 |
| PIXEL_MERGE | P3 | S | NEF layout and output formats | AP-026, AP-033 |
| PHOTO_ROTATION | P2 | S | EXIF and peer card writer | AP-026, AP-028, AP-033 |
| SHUTTER_SOUND | P3 | S | Sound service and burst scheduling | AP-026, AP-033 |
| VIDEO_LIMIT | P1 | S | Writer, parent, UI and stop logic | AP-018, AP-019, AP-027, AP-033 |
| VIDEO_BITRATE | P1 | T | Lookup ABI and encoder profiles | AP-019, AP-020, AP-027, AP-033 |
| RAW12 | P2 | S | Native RAW path and buffers | AP-018, AP-027, AP-033 |
| RAW10 | P3 | S | Performance limitations | AP-018, AP-027, AP-033 |
| RAW_COMPRESSION | P2 | S | NEF ABI and sustained capture | AP-027, AP-033 |
| OPEN_GATE | P2 | S | Sensor, ISP, encoder and playback geometry | AP-027, AP-033 |
| NLOG_NATIVE | P2 | R | True depth and encoder path | AP-027, AP-033 |
| NLOG8 | P3 | S | Tone response versus native N-Log | AP-018, AP-027, AP-033 |
| SLOW_SHUTTER | P2 | S | Timing, mux finalization and protection | AP-027, AP-033 |
| VIDEO_ROTATION | P2 | S | Native mux callbacks | AP-019, AP-027, AP-033 |
| PCM_AUDIO | P2 | S | PCM descriptors, phase and timestamps | AP-027, AP-033 |
| MOV_SYNC | P2 | S | Timeline and missing-frame accounting | AP-027, AP-033 |
| DUAL_RECORDING | P2 | S | Simultaneous RAW and standard workload | AP-027, AP-033 |
| VIDEO_SEGMENT | P2 | S | Boundaries, PCM continuity and recovery | AP-027, AP-033 |
| STORAGE_SPEED | P2 | S | Sustained SD and CFexpress throughput | AP-027, AP-028, AP-033 |
| PLAYBACK_FILTER | P2 | S | Playback task, index and filters | AP-028, AP-033 |
| PLAYBACK_ROTATE | P3 | S | Renderer and EXIF | AP-028, AP-033 |
| PLAYBACK_GATE | P2 | S | Decoder and Open Gate raster | AP-028, AP-033 |
| WIFI | P3 | S | Radio ABI and lawful profiles | AP-028, AP-033 |
| WEB_GALLERY | P3 | S | Authentication, access and bounds | AP-028, AP-033 |
| FTP_UPLOAD | P3 | S | Queue, credentials, memory and cards | AP-028, AP-033 |
| USB_PTP | P3 | S | External-AF PTP; general SDK open | AP-028, AP-033 |
| USB_AF | P3 | S | Native PTP and AF handoff | AP-025, AP-028, AP-033 |
| HDMI_HFR | P1 | R | Mode producer, EDID, timing and PHY | AP-031-R1, AP-031-R2, AP-031-R3, AP-031-R4, AP-031-R5, AP-031-R6, AP-031-R7, AP-031-R8, AP-031-R9, AP-031-R10, AP-031-R11, AP-031-R12, AP-031-R13, AP-031-R14, AP-031-R15, AP-032, AP-033 |
| HDMI_NLOG_HFR | P1 | R | Actual 10-bit 4:2:2 and unique frames | AP-031-R1, AP-031-R2, AP-031-R3, AP-031-R4, AP-031-R5, AP-031-R6, AP-031-R7, AP-031-R8, AP-031-R9, AP-031-R10, AP-031-R11, AP-031-R12, AP-031-R13, AP-031-R14, AP-031-R15, AP-032, AP-033 |

Source: AP-PUB-001 export, FEATURE_MATRIX.json and RESEARCH_BACKLOG.json. See [cross-cutting questions](cross-cutting-questions.md).

The final column preserves the research-package associations recorded in the source catalogue. An association identifies relevant work, not successful implementation or validation. Later cross-cutting studies are documented separately in the [expanded evidence audit](archive-audit-2026-12-14.md). Some early packages do not have a structured report in the supplied export.

## Later planning overlay

AP-054-R1–R3 retained all 91 IDs and the original priority and evidence classifications. A separate [implementation decision matrix](../integration/decision-matrix.md) records provisional source strategies and acceptance criteria. These are not changes to the historical catalogue, nor semantic approvals. The proposed HDMI_NLOG_HFR dependency on HDMI_HFR and the hypothetical thermal dependency separation require explicit review before any graph change.

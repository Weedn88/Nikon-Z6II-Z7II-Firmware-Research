# Provisional implementation decision matrix (AP-054-R3)

All 91 historical catalogue IDs and priorities are retained. PORT = port an existing reference, COMBINE = integrate existing references, NATIVE = prefer a native Z6 II reference, OWN = targeted development, GATE = infrastructure or safety requirement. These are proposals, not validated implementations. All 91 proposals have reference matches; zero semantic approvals. Original evidence categories and research-package associations remain in the [catalogue](../research/feature-catalogue.md).

## Preferred source architecture

| Layer | Provisional source preference |
|---|---|
| Host and ABI | Argus/xioi native interfaces; Z7 II failure handling; neither placement chosen |
| Registry and hooks | Z7 II feature registry, with explicit preflight and rollback |
| Input/property | Argus physical input; Z7 II logical routing; validate native property calls |
| Menu/settings | Argus/xioi native integration, xioi menu_locale, common Z7 II architecture |
| Frame/video | Z7 II frame_producers and movie capture ownership; xioi native RAW references |
| AF | Argus Z8-style UI; Z7 II custom_wide_af, afc_feedback, shortcut and tracking; Z6 II AF Models |
| Photo | Argus pre-capture; Z7 II capture, pixel shift/merge and shutter references |
| Display | xioi and Z7 II; photo_highlights for missing native zebra implementation |
| Internal video | xioi native RAW; Z7 II movie RAW, Open Gate and related references |
| HDMI | Own research on native pipeline, shared frame architecture |
| Playback/connectivity | Z7 II plugins; native protocols separately verified |
| Binary comparison | Huginn as reference only |

19 decision corrections concern HOST, HOOK_SDK, FRAME_SDK, GERMAN_UI, ZEBRAS, FOCUS_DISTANCE, AF_MODELS, AF_LOW_LIGHT, FLEXIBLE_COLOR, USER_U123, RAW12, OPEN_GATE, NLOG_NATIVE, NLOG8, DUAL_EXPEED, USB_PTP, HDMI_HFR, HDMI_NLOG_HFR and THERMAL. Seven additional exact references cover frame producers, localization, zebra integration and RAW geometry. NLOG8 retains its historical strategy label solely for accounting; it is not true N-Log. Candidate source paths include directory/pattern matches, not selected files or licenses. The table summarizes the actual AP-054-R3 acceptance requirements and the matching AP-054-R2 source-reference groups, supplemented by the seven later exact references. Paths are public upstream repository-relative references, not source contents. Wildcards and directories designate candidate groups rather than selected individual files. Research references are work-package identifiers only. The unresolved xioi zebra wildcard is omitted; its missing headers are explicitly documented. See [pinned upstream revisions](../UPSTREAM.md).

## Foundations

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| BUILD_SYSTEM | P0 | OWN | Z7 II: `extensions/build_modules.py`; Z7 II: `tools/build-master` | Reproducible isolated builds and unique patch manifest |
| DIAGNOSTICS | P0 | COMBINE | Z7 II: `extensions/plugins/diagnostics`; Z7 II: `extensions/plugins/firmware_info` | Bounded diagnostics and failure status without new crash paths |
| EMULATION | P0 | GATE | qemu-expeed: `qemu/expeed6.c`; z7ii-qemu: `tools/build.py` | Positive and negative tests; do not infer physical recovery |
| HOOK_SDK | P0 | COMBINE | Z7 II: `extensions/sdk/core/features.c`; Z7 II: `extensions/sdk/core/live_hooks.h`; Z7 II: `extensions/tools/inline_hooks.py` | Exclusive hook ownership, preflight and rollback |
| HOST | P0 | COMBINE | Argus: `src/host`; xioi: `z62_extensions/host`; Z7 II: `host` | Safe placement, ABI, partial initialization and native fallback |
| LICENSE | P0 | GATE | Research AP-035 | File-level reuse rights and provenance |
| MEMORY_MAP | P0 | GATE | qemu-expeed: `qemu/expeed6.c`; qemu-expeed: `qemu/expeed6_lli.c`; Research AP-029 | Required regions and measured resource budgets |
| RECOVERY | P0 | GATE | Research AP-052 | Independent recovery before flash approval |
| THERMAL | P0 | GATE | Research AP-052 | Preserve native temperature, battery and overload protection |
| TOOLCHAIN | P0 | GATE | Research AP-053; Research AP-053 | Synthetic tools validated; module ABI and segment permissions remain open |

## Shared SDKs

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| FRAME_SDK | P0 | COMBINE | xioi: `z62_extensions/sdk/raw12_video.h`; Z7 II: `extensions/sdk/movie/movie_capture.c`; Z7 II: `extensions/sdk/display/frame_producers.c`; Z7 II: `extensions/sdk/display/frame_producers.h` | Frame format, buffer ownership, lifetime and DMA |
| INPUT_SDK | P0 | COMBINE | Argus: `src/plugin/z62_af_z8ui.h`; Z7 II: `extensions/plugins/f2_controls`; Z7 II: `extensions/sdk/core/shutter_input.c` | Unambiguous physical and logical event routing |
| MENU_SDK | P0 | COMBINE | Argus: `src/sdk/z62_menu.h`; xioi: `z62_extensions/sdk/menu.h`; xioi: `z62_extensions/sdk/native_menu.h`; Z7 II: `extensions/sdk/menu` | One native SDK; verify tables and callback contracts |
| PROPERTY_SDK | P0 | COMBINE | Argus: `src/sdk/z62.h`; Z7 II: `extensions/plugins/af_area_shortcut`; Z7 II: `extensions/sdk/menu/af_control_bindings.h` | Native read/write contracts and correct task context |
| SETTINGS_SDK | P0 | COMBINE | Argus: `src/sdk/z62_config.h`; Z7 II: `extensions/plugins/f2_controls`; Z7 II: `extensions/plugins/af_area_shortcut` | Atomic persistence, defaults, migration and profiles |
| VIDEO_SDK | P0 | COMBINE | xioi: `z62_extensions/sdk/raw12_video.h`; Z7 II: `extensions/sdk/movie/movie_capture.c` | One owner for modes, timing and resources |

## Controls

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| AFON_CONTROLS | P1 | COMBINE | Argus: `src/plugin/z62_af_z8ui.h`; Z7 II: `extensions/plugins/f2_controls` | Preserve native AF-ON under all assignments |
| DIAL_CONTROLS | P1 | PORT | Z7 II: `extensions/plugins/f2_controls` | Unambiguous dial events and native fallback |
| F2_CONTROLS | P1 | PORT | Z7 II: `extensions/plugins/f2_controls` | Menu assignment and conflict checks |
| FN_BUTTONS | P1 | PORT | Z7 II: `extensions/plugins/f2_controls` | Separate and reproducible physical Fn1/Fn2 |
| G2_CONTROLS | P1 | OWN | Z7 II: `extensions/plugins/f2_controls`; Z7 II: `extensions/sdk/menu/f2_menu.c` | Separate photo and video assignments |
| GERMAN_UI | P1 | COMBINE | xioi: `z62_extensions/sdk/native_menu.h`; Z7 II: `extensions/sdk/menu`; xioi: `z62_extensions/sdk/menu_locale.h` | Complete German text, resource lengths and character set |
| I_MENU | P1 | COMBINE | xioi: `z62_extensions/sdk/menu.h`; Z7 II: `extensions/sdk/menu` | Native i-menu entries and callback conflicts |
| JOYSTICK | P1 | OWN | Z7 II: `extensions/plugins/f2_controls` | Verify direction and press events |
| KEY_GESTURES | P1 | COMBINE | Argus: `src/plugin/z62_af_z8ui.h`; Z7 II: `extensions/plugins/composition_reference` | Conflict-free click, double-click, hold and release |
| RECALL_SHOOTING | P1 | OWN | Z7 II: `extensions/plugins/af_area_shortcut`; Z7 II: `extensions/plugins/f2_controls` | Save, temporarily apply and correctly restore settings |
| USER_U123 | P1 | COMBINE | Argus: `src/sdk/z62_config.h`; Z7 II: `extensions/plugins/af_area_shortcut` | Separate profiles; no stale snapshot restoration |
| ISO_DOUBLE | P2 | PORT | Z7 II: `extensions/plugins/iso_double_click` | Double-click without losing native ISO function |
| LENS_BUTTONS | P2 | OWN | Z7 II: `extensions/plugins/f2_controls` | Lens events and supported lens compatibility |
| OTHER_BUTTONS | P2 | COMBINE | Z7 II: `extensions/plugins/f2_controls`; Argus: `src/plugin/z62_af_z8ui.h` | Native events without duplicate assignments |

## Autofocus

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| AF_AIRCRAFT | P1 | PORT | Z7 II: `extensions/plugins/aircraft_af` | Validate detection and tracking separately |
| AF_AREA_SHORTCUT | P1 | COMBINE | Argus: `src/plugin/z62_af_z8ui.h`; Z7 II: `extensions/plugins/af_area_shortcut` | Snapshot once on press, restore once on release, safe abort paths |
| AF_BIRD | P1 | COMBINE | AF Models: repository-level candidate; Z7 II: `extensions/plugins/bird_af` | Model, inference and native AF integration |
| AF_C1_C2 | P1 | PORT | Z7 II: `extensions/plugins/custom_wide_af` | Native Z6 II geometry and presets |
| AF_CONFIRM | P1 | PORT | Z7 II: `extensions/plugins/afc_feedback` | Accurate focus confirmation without misleading indications |
| AF_MODELS | P1 | COMBINE | AF Models: repository-level candidate; Z7 II: `extensions/plugins/bird_af`; Z7 II: `extensions/sdk/core/subject_af_slave.c` | Model formats, classes, inference memory and AF provider |
| AF_REACQUIRE | P1 | PORT | Z7 II: `extensions/plugins/tracking_reacquire` | Controlled reacquisition without stale AF states |
| AF_TRACKING | P1 | PORT | Z7 II: `extensions/plugins/subject_tracking` | Stable tracking and native AF fallback |
| AF_VEHICLE | P1 | PORT | Z7 II: `extensions/plugins/vehicle_af` | Vehicle detection and real focus integration |
| AF_Z8_UI | P1 | NATIVE | Argus: `src/plugin/z62_af_z8ui.h` | Conflict-free native and alternative input |
| AF_LOW_LIGHT | P2 | OWN | AF Models: repository-level candidate; Z7 II: `extensions/plugins/subject_tracking` | Reproducible improvement against native AF reference |
| AF_PEOPLE | P2 | PORT | Z7 II: `extensions/plugins/people_af` | People detection and native tracking contract |
| TRAP_FOCUS | P2 | PORT | Z7 II: `extensions/plugins/trap_focus` | Release only with valid focus state |

## Dual processor

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| DUAL_EXPEED | P2 | PORT | Z7 II: `host/dual_host.h`; Z7 II: `host/slave_loader.c`; Z7 II: `host/slave_startup.c`; Z7 II: `extensions/sdk/abi/slave_peer.h` | Slave startup, memory areas, synchronization and failure paths |

## Display

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| BATTERY_PERCENT | P1 | PORT | Z7 II: `extensions/plugins/battery_percent` | Accurate display without affecting protection |
| CUSTOM_DISP | P1 | PORT | Z7 II: `extensions/plugins/custom_disp` | Retain native display modes and common overlays |
| PORTRAIT_LCD | P1 | COMBINE | xioi: `z62_extensions/*portrait*`; Z7 II: `extensions/plugins/portrait_display` | Correct LCD orientation and touch/button coordinates |
| STARLIGHT | P1 | PORT | Z7 II: `extensions/plugins/starlight_view` | Brighter live view without altering capture |
| FLEXIBLE_COLOR | P2 | PORT | Z7 II: `extensions/plugins/flexible_color` | Correct colour parameters and native Picture Control persistence |
| FOCAL_LENGTH | P2 | PORT | Z7 II: `extensions/plugins/focal_length` | Correct focal length and lens changes |
| FOCUS_DISTANCE | P2 | COMBINE | xioi: `z62_extensions/*focus*` | Distance values and units verified against lens behaviour |
| GRID_LINES | P2 | PORT | Z7 II: `extensions/plugins/framing_grid`; Z7 II: `extensions/plugins/custom_disp` | Grid and orientation in native display modes |
| HISTOGRAM | P2 | COMBINE | Z7 II: `extensions/plugins/histogram_horizon`; xioi: `z62_extensions/*histogram*` | Correct luminance distribution and frame format |
| HORIZON | P2 | COMBINE | Z7 II: `extensions/plugins/new_horizon`; Z7 II: `extensions/plugins/histogram_horizon`; xioi: `z62_extensions/*horizon*` | Calibrated orientation and horizon rendering |
| PORTRAIT_EVF | P2 | OWN | Z7 II: `extensions/plugins/portrait_display` | Separate EVF pipeline and native viewfinder functions |
| WAVEFORM | P2 | PORT | Z7 II: `extensions/plugins/histogram_horizon` | Correct signal levels and frame ownership |
| ZEBRAS | P2 | COMBINE | Z7 II: `extensions/plugins/photo_highlights`; xioi: `z62_extensions/plugins/histogram_horizon_ram.c`; xioi: `z62_extensions/plugins/portrait_menu.c`; xioi: `z62_extensions/sdk/config.h` | Correct thresholds and native rendering |
| COMPOSITION | P3 | PORT | Z7 II: `extensions/plugins/composition_reference` | Reference image and unambiguous button ownership |
| SCREENSHOT | P3 | PORT | Z7 II: `extensions/plugins/screenshots` | Correct frame capture without display regressions |

## Photo capture

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| BURST | P2 | COMBINE | Argus: `src/plugin/pre_capture_native_queue.h`; Z7 II: `extensions/plugins/pre_capture` | Burst, buffers and file integrity |
| PHOTO_ROTATION | P2 | PORT | Z7 II: `extensions/plugins/photo_orientation` | Correct orientation and metadata |
| PIXEL_SHIFT | P2 | PORT | Z7 II: `extensions/plugins/pixel_shift` | Sensor movement, stabilization and capture sequence |
| PRECAP_JPEG | P2 | COMBINE | Argus: `src/plugin/pre_capture*`; Z7 II: `extensions/plugins/pre_capture` | Ring buffer, capture promotion and file integrity |
| PIXEL_MERGE | P3 | PORT | Z7 II: `extensions/plugins/pixel_merge` | Image merging and source-data integrity |
| PRECAP_RAW | P3 | OWN | Argus: `src/plugin/pre_capture_native_queue.h`; Argus: `src/plugin/pre_capture_ring.h`; Z7 II: `extensions/plugins/pre_capture` | RAW buffer lifetime and lossless storage |
| SHUTTER_SOUND | P3 | PORT | Z7 II: `extensions/plugins/shutter_sound` | Native shutter and correct sound control |

## Internal video

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| VIDEO_BITRATE | P1 | PORT | Z7 II: `extensions/plugins/movie_bitrate` | Respect encoder, media and thermal limits |
| VIDEO_LIMIT | P1 | COMBINE | xioi: `z62_extensions/*limit*`; Z7 II: `extensions/plugins/movie_limit` | Extend recording duration without bypassing protection |
| DUAL_RECORDING | P2 | PORT | Z7 II: `extensions/plugins/movie_raw` | Concurrent recording and data integrity |
| MOV_SYNC | P2 | COMBINE | Z7 II: `extensions/plugins/movie_raw`; xioi: `z62_extensions/sdk/raw12_video_pcm.h` | Audio/video synchronization and timebase |
| NLOG_NATIVE | P2 | OWN | Z7 II: `extensions/plugins/movie_open_gate/movie_nlog_completion.h` | Genuine internal log pipeline rather than Picture Control substitute |
| OPEN_GATE | P2 | PORT | Z7 II: `extensions/plugins/movie_open_gate` | Sensor format, timing, preview and recording pipeline |
| PCM_AUDIO | P2 | COMBINE | xioi: `z62_extensions/sdk/raw12_video_pcm.h`; Z7 II: `extensions/plugins/movie_raw` | PCM format, samples, timestamps and synchronization |
| RAW12 | P2 | COMBINE | xioi: `z62_extensions/sdk/raw12*`; Z7 II: `extensions/plugins/movie_raw`; xioi: `z62_extensions/sdk/raw12_hook_only.h` | Genuine RAW12, data format, DMA and shared video control |
| RAW_COMPRESSION | P2 | COMBINE | xioi: `tools/verify_raw_compress.py`; xioi: `z62_extensions/sdk/raw12*`; Z7 II: `extensions/plugins/movie_raw` | Decodability, fidelity and throughput |
| SLOW_SHUTTER | P2 | PORT | Z7 II: `extensions/plugins/movie_slow_shutter` | Consistent exposure and video frame timing |
| STORAGE_SPEED | P2 | COMBINE | xioi: `z62_extensions/sdk/raw12*`; Z7 II: `extensions/plugins/movie_raw` | Sustained write throughput without file corruption |
| VIDEO_ROTATION | P2 | COMBINE | Z7 II: `extensions/plugins/movie_rotation`; xioi: `z62_extensions/*rotation*` | Video orientation and metadata |
| VIDEO_SEGMENT | P2 | PORT | Z7 II: `extensions/plugins/movie_raw` | Segment boundaries, metadata and lossless continuation |
| NLOG8 | P3 | NATIVE | xioi: `docs/nlog8-picture-control.md`; xioi: `tools/generate_nlog8_pc.py` | Picture Control approximation explicitly distinct from genuine N-Log |
| RAW10 | P3 | NATIVE | xioi: `z62_extensions/sdk/raw10.h` | Bit-accurate RAW10 and decodability |

## HDMI

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| HDMI_HFR | P1 | OWN | Research AP-032; Research AP-032 | Stable UHD50p DX with 50 distinct frames/s |
| HDMI_NLOG_HFR | P1 | OWN | Research AP-032; Research AP-032 | Genuine 10-bit N-Log 4:2:2 at UHD50p |

## Playback

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| PLAYBACK_FILTER | P2 | PORT | Z7 II: `extensions/plugins/filtered_playback` | File filtering without data loss |
| PLAYBACK_GATE | P2 | PORT | Z7 II: `extensions/plugins/movie_open_gate` | Playback of extended video formats |
| PLAYBACK_ROTATE | P3 | PORT | Z7 II: `extensions/plugins/inverted_playback` | Correct playback orientation |

## Connectivity

| ID | Priority | Strategy | Reference candidates | Acceptance requirement |
|---|---|---|---|---|
| FTP_UPLOAD | P3 | PORT | Z7 II: `extensions/plugins/ftp_upload` | Network failures, write priority and file integrity |
| USB_AF | P3 | PORT | Z7 II: `extensions/plugins/usb_af` | Native AF events and USB connection state |
| USB_PTP | P3 | COMBINE | Z7 II: `extensions/plugins/usb_af` | Protocol contracts and controlled connection failures |
| WEB_GALLERY | P3 | PORT | Z7 II: `extensions/plugins/browser_gallery` | Authorized access and safe file operations |
| WIFI | P3 | PORT | Z7 II: `extensions/plugins/wifi_settings` | Native radio configuration and regulatory limits |

## Integration policy

Retain 13 historical conflict candidates and 10 HDMI hypotheses. Individually configurable features share only required services, not competing hosts. No hot unload is assumed. The proposed prerequisite of HDMI_NLOG_HFR on HDMI_HFR has not changed the actual graph. The universal thermal requirement remains mandatory even where no video SDK is needed. No new compatibility tests were executed in this consolidation. The 4,095 indexed pairs are not tests. Source rights, placement, memory, ABI, recovery and all native protection contracts remain open. No build or flash authorization.

[Conflicts](resource-conflicts.md) · [Roadmap](../ROADMAP.md) · [Validation](../validation/gates-and-requirements.md)

## Later evidence and planning authorization

The AP-PUB-002 source matrix confirms all 91 IDs, original priorities and dependencies. Of 149 original reference groups, 148 have matches, and seven additional exact references were recorded; one unresolved xioi zebra wildcard is retained as a documented limitation rather than an implementation reference. D01-R1 subsequently records approval of this plan for isolated development, not semantic approval of individual implementations. D02-R1 exercises all 4,186 single and pair selection requests using the unchanged catalogue and 23 conflict candidates. No native activation or runtime compatibility is approved. See [file-based audit](../research/delta-audit.md) and [development validation](../validation/synthetic-development.md).

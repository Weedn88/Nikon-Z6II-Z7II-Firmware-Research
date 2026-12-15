# Photo capture, display and viewfinder

AP-023 and AP-026 surveyed display and capture implementations. The evidence supports a reference catalogue, not a completed Z6 II port.

## Capture pipeline

JPEG Pre-Capture and RAW Pre-Capture must be treated separately. The existence of a circular buffer for one representation does not establish the lifetime, bandwidth or completeness of full NEF data. Study the buffer lifecycle, promotion of buffered frames, trigger timing, exposure handling, card write behaviour and cancellation. The native sensor rate, AF activity, shutter mechanism and sustained storage rate are distinct constraints on burst performance.

Pixel Shift and Pixel Merge are also separate requirements: the first involves stabilization control, frame acquisition and calibration; the second involves image alignment and processing with its own memory demand. Upstream Z7 II documentation reports hardware work for these features. This project did not independently verify them on a Z6 II. Photo rotation, metadata and shutter sound are separate lower-level controls.

## Display subsystem

| Functional area | Remaining research |
|---|---|
| Custom DISP | Native display pages and layout ownership |
| Portrait LCD / EVF | Separate rendering paths; viewfinder orientation is still explicitly open |
| Battery percent | Native active-battery reporting and grip configurations |
| Focal length / focus distance | Lens protocol values; distinguish relative focus movement from absolute distance |
| Horizon and grid | Sensor interpretation, geometry, display vs viewfinder behaviour |
| Histogram, waveform, zebras | Frame source, processing latency, accuracy and safe coexistence with video |
| Starlight view | Live view gain, frame rate and focus interactions |
| Composition reference | Overlay resource ownership and input conflicts |
| Screenshots | Capture source and storage requirements |
| Flexible Color | Picture Control integration and settings persistence |

AP-023 recorded source and native references; subsequent catalogue reviews promoted selected entries from research-required to source/static evidence. No promotion constitutes an independent hardware test. Combined RAW capture, display processing and AF must be evaluated using real resource budgets rather than simply counting plugins.

## Refined source selection (AP-049-R1/R2)

The xioi photo-zebra integration contains 37 candidate text matches across the source/documentation search, including menu, configuration, localization and live-view update interfaces. However, the two referenced implementation headers (photo_zebra.h and photo_zebra_menu.h) were absent from the pinned tree and the examined source copy. A complete native zebra implementation cannot be claimed. Prefer the Z7 II photo_highlights implementation reference with the native xioi integration; validate frame sampling, thresholds and LCD/EVF ownership separately.

The focus-distance probe is diagnostic evidence, not a completed distance display. Flexible Color should reuse architectural ideas only where appropriate; camera-specific calibration data must not be transplanted without verification.

## Additional primary display and capture evidence (AP-PUB-003)

The AP-023 display excerpts specify a bounded overlay command buffer in Argus: a claimed capacity of 42 commands of 16 bytes each, with a conservative software guard limiting occupancy to 40. This is a source-derived capacity claim, not a newly measured native limit. The xioi portrait implementation rotates shooting information and supported menus, not the scene image; main MENU, playback and unsupported overlays retain their native layout.

The pinned Z7 II Custom DISP documentation distinguishes photo rear-LCD pages from the native EVF, movie, playback, menu and magnified live-view policies. At least one page must stay enabled. Page persistence is deferred until the display is idle after at least 0.4 seconds without switching. Upstream describes 153 legacy and 240 detailed-information cases, 48 menu/config selections, two LCD mask banks and language checks involving 36 tables, 864 labels and 165 glyph outlines. These are upstream test descriptions, not locally executed regressions. A documented photo-to-movie display handoff freeze and later fix are particularly relevant to preserving native display ownership. Enlarged C1/C2 focus boxes also required upstream fixes for bitmap capacity/coloured edges. None of these fixes is established on Z6 II.

AP-026 source evidence distinguishes RAW/JPEG exposure-group eviction and ordering from individual file buffering. The Argus reference describes separate 384 and 160 MiB pools; full pools evict the oldest exposure group, late/out-of-order frames are grouped by exposure ID, and dual-card routing is described for overflow, backup and separate RAW/JPEG destinations. Its historical V3 regression document records 10/10 tests after correction of three harness defects and one diagnostic semantics issue. This is an upstream historical module test, not the current combined firmware.

For Z7 II Pixel Shift, the upstream 224-NEF/14-series measurements used FX/L 14-bit, 28 mm, 1/8 s, f/2.8 and ISO 64. One comparison of original versus column-grouped acquisition found first-step ranges of 0.431–0.442 versus 0.514–0.515 pixels; the reported zero-time-separation interpolation was 0.490–0.491 pixels. This indicates between-frame drift as a calibration confound; movement within an exposure remains unresolved. Upstream output raster sizes are 8256 × 5504 for 4/8 shots and 16512 × 11008 for 16/32 shots. Four-shot merge times were 74.411 s for TIFF and 75.011 s for NEFX; a separate 16-shot trial reported approximately four minutes for JPEG and eight for DNG. These are upstream Z7 II results, not Z6 II throughput or accuracy predictions.

Evidence: AP-023 display_primary_evidence/display_risk_context and AP-026 photo_performance_evidence; upstream Custom DISP, Pixel Shift and Pixel Shift Measurements documentation and Argus V3 regression. [Text audit](text-evidence-audit.md).

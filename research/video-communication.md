# Video pipeline, storage and communication

AP-018 through AP-020 and AP-027 examined existing native video interfaces, encoder profiles and community RAW/video extensions. AP-028 expanded the survey to playback, networking and USB. The HDMI study is separately documented in [HDMI research](../hdmi/README.md).

## Video research matrix

| Domain | Current question |
|---|---|
| Video duration and bitrate | Native runtime state and encoder profile semantics; avoid confusing a table value with an enforced operating limit |
| RAW12 / RAW10 | Confirm sensor/sample depth, packing, buffer lifetime and native frame delivery |
| RAW compression | Determine loss properties, throughput and processor/memory costs |
| Open Gate | Actual sensor readout, aspect ratio, output dimensions and playback path |
| Internal N-Log | Trace processing from sensor/ISP through the encoder; verify actual encoded bit depth |
| N-Log 8-bit | Distinguish transfer characteristic from bit depth and from 10-bit internal recording |
| Slow shutter | Exposure integration and frame timing compatibility |
| PCM audio / MOV sync | Audio sample clock, timestamps, drift and interleaving |
| Dual recording / segmentation | Simultaneous streams, file boundaries and sustained card access |
| Video orientation | Native metadata and playback compatibility |

The AP-027 survey recorded 176 selected source files and 55 native resource-reference lines. The presence of encoder or RAW source is not proof of supported format, performance or image quality on the Z6 II. The upstream z7ii-extensions changelog reports specific Open Gate playback tests on a Z7 II; these are external observations, not results from this project.

The internal 10-bit N-Log question is particularly relevant to the external high-frame-rate HDMI target: a common ISP or frame preparation path may exist. This is a hypothesis; current evidence does not establish a common pipeline or a capability to supply genuine 50 distinct frames each second.

## Communication and playback

AP-028 recorded candidates for filtered/rotated playback, Open Gate playback, Wi-Fi, browser gallery, FTP, USB/PTP and USB autofocus. It also collected storage and display references. Review native protocol interfaces and camera-model differences, enforce access controls, and consider card ownership and resource contention. Networking should not be assumed independent of high-throughput recording, and model-specific radio hardware capabilities must be established separately.

The project has not tested a combined network/storage workload on hardware. See the [conflict matrix](../integration/resource-conflicts.md).

[Paired encoder-table comparison](encoder-comparison.md) records the independently reconciled 19 rows per camera and the limitations of their interpretation.

## Frame ownership and producer limitations (AP-049-R2/R3)

Eight targeted video source files were present; seven source files were then reviewed in greater depth. The Z7 II frame_producers interface has 18 native callback-entry references, atomic conditional replacement of expected native handlers, refresh on mode changes and distinct standby/record completion continuations. It leaves unexpected handlers alone. This is the preferred architectural reference for FRAME_SDK, not a verified Z6 II port. The shared recording completion entry is also referenced by movie_nlog_completion, which retains a completed frame through display dispatch and preserves native wait/timeout handling. This is evidence for frame lifetime and callback ownership, not a complete internal N-Log encoding path.

The xioi raw12_hook_only geometry logic accepts codes for 23.976, 24, 25, 29.97, 30, 50, 59.94 and 60 fps, with UHD/FHD dimensions, pitch, alignment and bounded packed RAW buffer checks. The STABLE_PHASE build variant restricts capture to a particular FHD 29.97p reference geometry. Acceptance of an HFR code does not establish sustained UHD RAW capture or a processed HDMI N-Log stream. The Z7 II ISP-input and RAW mode-profile sources provide reference architecture and diagnostic fields, not independent Z6 II frame measurements.

NLOG8 is a Picture Control approximation rather than true N-Log. General USB/PTP support is not established by a USB-AF implementation alone.

### Quantitative bounds of the inspected RAW reference

The inspected xioi geometry guard distinguishes requested UHD (3840 × 2160) and FHD (1920 × 1080) from actual RAW buffer dimensions. Its accepted UHD buffer range is 3800–4096 pixels wide and 2136–2304 high; the FHD range is 1920–2100 by 1080–1200. Both dimensions must be even. Pitch is 16-byte aligned, at least the packed 12-bit row length and at most 8192 bytes. The source caps the single-frame buffer at 16 MiB (UHD) or 4 MiB (FHD). These are source guards, not observed physical buffers or safe allocation budgets.

The fractional rate codes 23, 29 and 59 are mapped to 24000/1001, 30000/1001 and 60000/1001 respectively. The STABLE_PHASE gate specifically requires 30000/1001 fps, a 2022 × 1138 input and 3040-byte pitch. The UHD cropping path in the inspected source is conditional on a separate preview-ring build variant. Do not equate geometry acceptance, output dimensions and sustained capture performance.

The Z7 II dispatcher uses six wrapper roles for 18 entries, including distinct standby and recording continuation slots. The shared recording completion slot is 0xb2bd0f98 on the Z7 II. Conditional atomic replacement protects expected native entries against replacement of unexpected handlers; leasing a continuation does not demonstrate safe callback quiescence or transactional rollback. The Z6 II RAW worker uses a different reinstallation mechanism. A common frame SDK must reconcile these ownership models rather than install them independently.

Evidence: AP-049-R3, frame_producers.c/.h, raw12_hook_only.h and raw12_video.h at pinned upstream revisions. No implementation code is reproduced; no new native execution or hardware validation was recorded.

## Additional measured upstream networking and video evidence (AP-PUB-003)

The AP-028 excerpts preserve three distinct measurement scopes in the Z7 II Wi-Fi documentation. The following values are reported for a single upstream comparison on a Hong Kong-market camera, not newly measured or recommended regulatory settings.

| Upstream configuration | Same six 8256 × 5504 photos, total transfer time | Same 48.1 MB RAW, app rate / elapsed time |
|---|---:|---|
| Native region setting | 57.48 s | 1.7 MB/s / 28.3 s |
| Mainland China setting, 80 MHz off | 33.65 s | 3.0 MB/s / 16.3 s |
| Mainland China setting, 80 MHz on | 36.97 s | 2.8 MB/s / 17.2 s |

Separate client connection snapshots report 200 and 433.3 Mbit/s negotiated rates for the two 5 GHz configurations. These were not simultaneous measurements of the phone transfers. Higher negotiated rate did not yield proportional application throughput. Signal conditions, card access, client and protocol overhead remain confounders. Retain the applicable local radio rules; this table is historical comparison evidence, not a recommendation to change regulatory region.

The upstream FTP documentation reports approximately 2.5 to 4.5 MiB/s with a 4 MiB TCP buffer, and one 4.63 MiB/s transfer. The buffer is optional, reusable while connected, and falls back to ordinary buffering on allocation failure. The gallery documents a similar optional allocation for originals/ZIP of at least 4 MiB and postponement of the idle disconnect timer while active. A later source revision reports SD MOV/MP4 upload support for files below 4 GiB; an older revision had a 256 MiB JPEG/NEF bound. These are revision-specific upstream claims, not validated Z6 II limits or evidence of safe concurrent recording.

AP-026's retained Z7 II changelog also describes an FX UHD30p, one-second slow-shutter AAC clip with matched 6 min 43 s video and audio durations after correcting dropped tail frames. One successful reported case does not prove general timing correctness or removal of recording limits.

Evidence: AP-028 primary_documentation, upstream docs/wifi-settings.md, docs/ftp-upload.md and docs/browser-gallery.md; AP-026 photo_performance_evidence. [Text audit](text-evidence-audit.md).

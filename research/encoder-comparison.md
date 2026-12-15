# Comparative encoder-table evidence

AP-019 and AP-020, Nikon Z6 II and Z7 II C1.70. This study concerns candidate native encoder parameters, not a released encoder modification.

## Reconciliation of the saved records

The AP-020 table export contains 19 rows for each camera. Comparing the eight recorded fields of every corresponding row yields **19/19 identical rows and 152/152 equal fields**. Ten rows describe 3840 × 2160 and nine describe 1920 × 1080. The best native Z6 II candidate agrees with eight recorded reference rate anchors and all nineteen geometry comparisons. Nearby alternative candidates have at most five matching rate anchors and no geometry or complete row matches.

The following table summarizes the recorded average and peak rate fields. Frame-rate values are derived from the recorded timescale and frame duration. Rows with equal parameters are grouped. These are stored parameter values, not measurements of compressed output or a verified enumeration of selectable menu modes.

| Raster | Nominal cadence (fps) | Row count | Average field (Mbit/s) | Peak field (Mbit/s) |
|---|---:|---:|---|---|
| UHD | 59.94 | 2 | 300 | 360 |
| UHD | 50 | 2 | 300 | 360 |
| UHD | 29.97 | 2 | 120 / 60 | 144 / 72 |
| UHD | 25 | 2 | 120 / 60 | 144 / 72 |
| UHD | 23.976 | 2 | 120 / 60 | 144 / 72 |
| Full HD | 59.94 | 2 | 48 / 24 | 56 / 28 |
| Full HD | 50 | 2 | 48 / 24 | 56 / 28 |
| Full HD | 29.97 | 2 | 24 / 12 | 28 / 14 |
| Full HD | 25 | 2 | 24 / 12 | 28 / 14 |
| Full HD | 23.976 | 1 | 24 | 28 |

## Native reference evidence

The AP-020 report records two candidate table readers in each camera. The identified Z6 II lookup window has a normalized instruction-shape similarity of 1.0 to its Z7 II reference. It is not marked as a confirmed function. Separate movie UI, recording and mux references were also identified, but a complete runtime ownership path has not been established. A division routine is byte-identical across the compared windows; its ABI was not verified.

The Z7 II extension reports selective rate-target changes and standalone footage measurements. These are distinct from the original stored table and from the Z6 II project's own static comparison.

## Interpretation

Matching native encoder parameter rows support a bounded cross-model relationship, not interchangeable code, proof of native 10-bit internal recording, guaranteed HDMI bandwidth, or safe operation of an encoder modification. Runtime entry contracts, menu reachability, actual output cadence, encoder behavior, and sustained thermal/storage effects remain open. No native encoder execution, new firmware build or hardware test was performed by AP-020.

This chapter draws on the AP-020 summary, candidate comparison and paired table report. The complete journal in AP-PUB-002 now recovers F-162–F-168 under their original identities. The native table candidates are 0x1091d594 (Z6 II) and 0x10918ad4 (Z7 II); lookup candidates are 0x10523e0a and 0x1052109e respectively. The division routine was corrected to ARM decoding and has 96 identical bytes, with arithmetic ABI untested. Callback literals do not establish runtime registration. The recovered claim-mask analysis records Open Gate exclusion against RAW and Slow Shutter and RAW priority over Slow Shutter; it does not establish a blanket three-way exclusion. These are historical static/source findings, not new execution. See [recovered evidence](findings-470-573.md#recovered-ap-020-records).

[Video research](video-communication.md) · [HDMI research](../hdmi/README.md) · [Numbered findings](findings.md)

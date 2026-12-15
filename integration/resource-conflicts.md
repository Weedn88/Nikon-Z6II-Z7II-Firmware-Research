# Resource and compatibility research

AP-030 identified 13 function combinations to evaluate before selecting a modular integration. These classifications reflect source observations or possible shared resources, not independently established Z6 II incompatibilities.

| Combination | Recorded evidence classification | Resource |
|---|---|---|
| Open Gate + RAW12 | Source-exclusive | Movie capture |
| Open Gate + Slow Shutter | Source-exclusive | Movie capture |
| RAW12 + Slow Shutter | Priority/compatibility open | Movie timing |
| Open Gate + Waveform | Upstream fix reported | Branch island |
| Slow Shutter + f2 controls | Upstream fix reported | Input dispatch |
| RAW Pre-Capture + Pixel Shift | Validation required | Capture ownership |
| JPEG Pre-Capture + Trap Focus | Validation required | Shutter control |
| Z8-style AF UI + AF-ON controls | Validation required | Physical AF-ON |
| AF-area shortcut + composition | Validation required | Button ownership |
| RAW12 + Dual EXPEED | Validation required | Processor, DMA and memory |
| RAW Pre-Capture + Dual EXPEED | Validation required | Processor memory |
| RAW Pre-Capture + FTP | Validation required | Card writes/reads and heap |
| Browser gallery + FTP | Validation required | Network buffers and card I/O |

Absence of identical absolute hook addresses in the initial scan does not exclude overlapping instruction ranges, shared branch islands, callbacks, interrupts or dynamic resource conflicts. Shared SDKs need explicit ownership and native fallback; resource estimates must be distinguished from measured budgets. New HDMI modes must be incorporated into this matrix after the actual pipeline and physical link are better understood.

## Proposed arbitration contracts (AP-051-R2)

| ID | Combination (as above) | Required integration rule |
|---|---|---|
| C01 | Open Gate + RAW12 | Exclusive active movie mode |
| C02 | Open Gate + Slow Shutter | Exclusive active movie mode |
| C03 | RAW12 + Slow Shutter | Block concurrency pending timing validation |
| C04 | Open Gate + Waveform | Verify patch-range ownership |
| C05 | Slow Shutter + f2 | Verify event routing |
| C06 | RAW Pre-Capture + Pixel Shift | Block conflicting capture ownership |
| C07 | JPEG Pre-Capture + Trap Focus | Arbitrate shutter triggers |
| C08 | Z8-style AF UI + AF-ON | Preserve native AF-ON |
| C09 | AF-area shortcut + composition | Reject conflicting button assignments |
| C10 | RAW12 + Dual EXPEED | Verify DMA/memory budgets |
| C11 | RAW Pre-Capture + Dual EXPEED | Verify shared memory budget |
| C12 | RAW Pre-Capture + FTP | Give capture writes priority |
| C13 | Browser gallery + FTP | Verify shared network/card I/O budget |

These are requirements, not implemented conflict resolution.

## Additional HDMI hypotheses (AP-054-R1)

| HDMI combination | Resource to evaluate |
|---|---|
| N-Log HFR + internal N-Log | Processed colour pipeline |
| N-Log HFR + RAW12 | Frame format and memory |
| HFR + Open Gate | Sensor and video timing |
| HFR + Slow Shutter | Exposure and cadence |
| HFR + Dual EXPEED | DMA and memory |
| HFR + Dual Recording | Pipeline and storage |
| N-Log HFR + Waveform | Frame format and colour |
| N-Log HFR + Zebras | Frame format and display |
| HFR + bitrate changes | Video pipeline |
| N-Log HFR + AF models | Inference and frame budget |

All ten are hypotheses. The 4,095 indexed unordered pairs cover the 91-record catalogue combinatorially, not 4,095 executed compatibility tests. The 23 candidates do not exhaust higher-order resource interactions. A later source review identified a specific shared Z7 II recording completion slot between the common frame dispatcher and N-Log completion helper; it is an ownership anchor, not a demonstrated runtime failure. See [video research](../research/video-communication.md).

# Conditional UHD high-frame-rate HDMI development plan

AP-049-R1–R3 and AP-054-R3. Primary objective: 3840 × 2160 at 50 distinct frames/s, genuine 10-bit N-Log 4:2:2. Secondary objective: 60000/1001 fps. Prefer the stock DX UHD50p sensor mode; an additional FX HFR mode is deferred, not declared impossible. Nikon documents DX-only UHD50/60 internal recording on the Z6 II and limitations on HDMI output. See the [Nikon online manual](https://onlinemanual.nikonimglib.com/z7II_z6II/en/) and [HDMI research](README.md). Stock internal recording is not proof of an external processed HFR stream.

| ID | Stage | Required evidence | Status |
|---|---|---|---|
| H01 | Baseline | Historical report identities and exact test scope | Archive baseline verified; no rerun |
| H02 | Mode request | Actual requester and 25/30p reduction | Open |
| H03 | Frame producer | Dimensions, buffer format, unique 50 fps cadence, lifetime/DMA, processed depth | Open |
| H05 | Hardware capability | Controller revision, supported physical PHY and clock | Open; investigate early |
| H04 | Timing | Consistent HFR mode and timing, no stock regressions | Conditional on H02/H05 |
| H06 | Link negotiation | EDID, SCDC, scrambling and clock ratio | Open |
| H07 | N-Log | Genuine 10-bit N-Log 4:2:2 end to end | Open |
| H08 | Integration | Common video/frame SDK, ownership and budgets | Proposed |
| H09 | Regression | Stock modes, audio, hotplug and native fallback | Partial historical control-path evidence |
| H10 | Physical validation | Link stability, distinct frames, depth, colour response, protection | Not authorized |
| H11 | Secondary HFR | 59.94p after primary validation | Deferred |

After H01 and stock reference measurements, H02/H03/H05 should be investigated in parallel; progress to timing, negotiation and N-Log only with justified feasibility. Actual hardware measurements may require a separately authorized diagnostic implementation. A nominal output format, repeated frames, padded 8-bit data or a Picture Control approximation cannot satisfy the primary goal.

## Stock reference experiment design

| Case | Requested recording mode | HDMI depth | Requested profile |
|---|---|---|---|
| B01 | UHD25p | 8 | Off |
| B02 | UHD25p | 10 | N-Log |
| B03 | UHD50p | 8 | Off |
| B04 | UHD50p | 10 | Off |
| B05 | UHD50p | 10 | N-Log |
| B06 | UHD50p | 10 | HLG |
| B07 | FHD50p | 10 | N-Log |
| B08 | UHD59.94/60p | 10 | N-Log |

These are proposed requests, not claims that all combinations are selectable. Compare Auto and 2160p output settings where available; document unsupported combinations rather than forcing them. Record actual resolution, rational cadence, distinct-frame rate, signalled depth/chroma, profile response, image area, preview/record state, sink capability and EDID. A moving test pattern helps distinguish duplicate frames. No measurements have been conducted. Stock reference measurements alone cannot establish unexposed physical 594 MHz operation.

## Integration and stop conditions

The Z7 II shared frame dispatcher is a source-derived architecture candidate; its recording completion anchor overlaps the N-Log completion helper. Port only after native contracts are established. HDMI_HFR and HDMI_NLOG_HFR have separate acceptance criteria: real UHD50p transport and distinct frames; then genuine 10-bit N-Log 4:2:2. The latter requires the former in the proposed graph, not an authorized graph change.

Do not proceed with unverified electrical values, unsupported PHY settings, unavailable true HFR frames, unresolved DMA/memory ownership, regression of original modes or inability to retain native protection. Standard UHD50 and 60 4:2:2 timing uses the same nominal 594 MHz character rate; lower frame rate does not itself solve the link clock. No hardware capability, new output mode, or firmware/flash approval is claimed.

[Integration conflicts](../integration/resource-conflicts.md) · [Validation gates](../validation/gates-and-requirements.md)

## Subsequent planning status

D01-R1 records approval of the HDMI development plan for isolated development only. No stock reference measurement, native HFR producer or physical link capability was validated in the later export. D02-R1's single HDMI_NLOG_HFR request resolves 18 planning records under the unchanged baseline; the extended-video example flags five conflict candidates. These are selection-graph results, not video tests. The H02/H03/H05 feasibility gates and physical validation remain open. See [development evidence](../validation/synthetic-development.md).

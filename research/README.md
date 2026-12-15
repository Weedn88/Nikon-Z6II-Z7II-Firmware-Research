# Research overview

## Research questions

1. Which native firmware structures are genuinely shared by the Z6 II and Z7 II, and which are model-specific?
2. How do community host loaders, extension ABIs and native camera service calls relate to the original firmware?
3. What portions of camera behaviour can be validated through isolated execution, and where does the emulation model become unreliable?
4. Which functional extensions have concrete reference implementations, and which require new research?
5. Why does the native HDMI configuration omit high-frame-rate UHD modes, and what further constraints may exist beyond mode selection?
6. What common runtime, resource and recovery requirements must be resolved before evaluating a combined extension architecture?

## Scope and evidence

The project examines C1.70 on both cameras. It uses pinned community reference revisions and a separately identified Huginn binary reference, without treating any external implementation as a Nikon-supported interface. The initial programme ran from source and firmware baseline inspection through native routine analysis, feature surveys, HDMI reverse engineering and offline planning. The present snapshot records work through AP-035; future packages remain research proposals.

| Category | Records | Meaning |
|---|---:|---|
| P0 | 16 | Shared infrastructure and safety foundations |
| P1 | 29 | Priority functional objectives |
| P2 | 33 | Further extensions |
| P3 | 13 | Lower-priority or additional features |
| Research required | 23 | Explicit unresolved research item |
| Source evidence | 57 | Relevant external source evidence identified |
| Static evidence | 11 | Relevant native/static evidence identified |

The original pre-HDMI catalogue had 89 entries; the two later HDMI objectives increased the total to 91. Classifications can coexist with unresolved implementation and hardware questions. Source-evidence promotions are not proof of port feasibility.

See [methodology](methodology.md), [evidence register](evidence-register.md) and [roadmap](../ROADMAP.md).

## Current research continuation

The initial scope above is historical. Subsequent work through AP-054-R3 is recorded in [subsequent findings](subsequent-findings.md), [integration decisions](../integration/decision-matrix.md) and [HDMI feasibility plan](../hdmi/development-plan.md). The earlier catalogue states are retained and no combined implementation has been approved.

## File-based evidence continuation

[AP-PUB-002](delta-audit.md) accounts for 96 additional reports and the complete 573-ID journal. Recovered and later records are in the [numbered addendum](findings-470-573.md). Isolated development through D02-R1 is presented separately in [synthetic development results](../validation/synthetic-development.md). At the AP-PUB-002 snapshot no combined firmware or QEMU boot had been verified; later stock-guest evidence is described below. The [text evidence audit](text-evidence-audit.md) now covers the separate archive of 82 older TXT reports. All 532 historical report entries are represented across the three archives; full semantic verification of every original source line is not claimed.

## Z6 II Linux runtime continuation (2026-12-15)

The [D11-R3E–R3L Z6 II C1.70 AF runtime supplement](z6ii-qemu-af-runtime.md) adds stock guest boot/UI and dynamic native input/property observations to the earlier offline research. Own combined firmware boot and physical hardware validation remain open. This supplement does not change the historical catalogue classifications or imply equivalent Z7 II findings.

## Development-era research delta (v0.10.0)

[Additional D03–D10 findings](development-research-delta.md) records static AF/geometry, MMU/hook, upstream, HDMI and RAW12/Open Gate feasibility investigations separately from [own implementation and validation evidence](../validation/z6ii-development-d02-d11.md). It distinguishes new observations, revalidation of earlier research and unresolved native requirements. The later stock QEMU measurements remain in their separate runtime chapter.

The subsequent [D11-R3M–R3Q native module record](../validation/z6ii-native-module-d11.md) distinguishes an own RAM-module/native-getter milestone reported by the VM audit from a complete native feature, live write test or own firmware boot. The original guest measurements remain the basis for the AF mapping.

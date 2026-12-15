# Expanded hook and resource audit

AP-051-R1 extends the earlier 13-entry [conflict matrix](resource-conflicts.md). It checked 20 Argus, 44 xioi and 421 Z7 II source files (485 in total).

| Static screening result | Count |
|---|---:|
| Write candidates | 729 |
| Address definitions | 34 |
| Installation candidates | 190 |
| Shared hook target candidates | 19 |
| Shared installation interface candidates | 41 |
| Cross-project Z6 II target candidates in this scan | 0 |
| Confirmed new conflicts | 0 |
| Conflicts resolved | 0 |

Counts arise from a source screening procedure. Shared addresses and installation interfaces are candidates for ownership analysis; distinct addresses do not rule out common buffers, task resources, menu slots or processor load. The zero result for cross-project native targets must not be interpreted as absence of conflicts.

## Why an AF-only configuration includes VIDEO_SDK

AP-034 showed VIDEO_SDK in the minimal AF Hold/Release plan. AP-051-R1 traced a path rooted in the mandatory THERMAL requirement. This is an observed graph dependency, not proof that the AF algorithm requires video services. Separating a universal safety constraint from a runtime module dependency deserves further technical review. No dependency or profile was automatically changed and no thermal protection is optional.

## Shared resources

The prior thirteen conflict candidates remain open. Five resource review requirements are recorded in the AP-051-R1 report. Memory/heap, processor and DMA usage, hooks and initialization ownership, input/GUI dispatch, and card/network workload require measurements or validated contracts. Historical Pre-Capture records describe 64 slots and a 544 MiB budget; this is not a measured peak allocation on our own hardware. Concurrent RAW, AI inference and recording are especially important to test.

Evidence: AP-051-R1 and AP-052-R1. No physical memory budget or recovery was verified.

The [resource budget review](resource-budgets.md) reconciles eight configured/static resource records and the five specific AP-051-R1 resource requirements.

## Targeted contract review (AP-051-R2)

Three apparent shared-name candidates were disambiguated in seven source records: the two count slots are distinct menu-label indices, input slots refer to distinct native entries, and status slots refer to different text indices. This rules out the specific shared-name inference, not every possible conflict. The Z7 II registry separates preparation from installation; its installation interfaces do not provide a complete transactional rollback guarantee. Movie capture arbitration explicitly excludes Open Gate with RAW or Slow Shutter; RAW and Slow Shutter still require a combined timing review. Eleven native menu literals were shared between the Argus and xioi references, supporting one native menu SDK rather than independent competing menu integrations.

Seven hypothetical dependency scenarios retained the mandatory THERMAL requirement while removing its VIDEO_SDK edge only in a simulated graph:

| Scenario | Conditional SDK baseline | Hypothetical count | Removed dependencies |
|---|---:|---:|---|
| Empty base | 12 | 10 | PROPERTY_SDK, VIDEO_SDK |
| AF Hold/Release | 17 | 16 | VIDEO_SDK |
| AF controls | 20 | 19 | VIDEO_SDK |
| AF models | 17 | 15 | PROPERTY_SDK, VIDEO_SDK |
| RAW Pre-Capture | 16 | 15 | VIDEO_SDK |
| RAW video | 14 | 14 | None |
| HDMI N-Log HFR | 15 | 15 | None |

All seven retained the thermal requirement; the last two retained VIDEO_SDK. No real dependency was altered and native protection has not been validated. These are counts of resolved catalogue records, not memory savings, executable sizes or performance measurements.

The 13 original combinations retain separate ownership/acceptance rules in [resource conflicts](resource-conflicts.md). Ten additional HDMI resource hypotheses are proposed; none is a verified conflict. No existing conflict was resolved.

### Exact candidate disambiguation

COUNT_SLOT is a menu-label index (Pixel Shift 290; Trap Focus 288), STATUS_SLOT is a resource index (New Horizon 299; Photo Status 1189). Three INPUT_SLOT references in the pinned Z7 II source designate distinct native entries: shutter 0xb23f7df8, i-menu 0xb1821a1c and menu input 0xb1824f14. Source-level values do not prove complete macro expansion, native ownership or concurrent safety.

The Argus/xioi native menu comparison identifies 11 common address literals. The candidate label entry is 0x10639c5b; six candidate callbacks are 0x1063e0c1, 0x1063e0cd, 0x1063e0d9, 0x1063e0dd, 0x1063e0df and 0x1063e105. Other references are 0x117d844c, 0x11816ecc, 0xc1853e24 and 0xc2028884. This is static reference agreement, not a verified common write operation or ABI. See [native anchors](../research/af-control-contract.md).

# Recovered and subsequent numbered findings

Read against the complete journal and AP-PUB-002 structured reports. The initial register was based on a filtered export. This addendum accounts for the recovered seven IDs and all 104 subsequent IDs F-470–F-573. Checkpoint-only entries are grouped explicitly; no private environment data or raw source is reproduced. F-463–F-469 already belong to the earlier register.

## Recovered AP-020 records

| ID | Evidence or disposition |
|---|---|
| F-162 | 19 input identities unchanged; seven reports generated; successful analysis/logging checkpoint |
| F-163 | Encoder table candidates Z6 II 0x1091d594, Z7 II 0x10918ad4 |
| F-164 | Encoder lookup candidates Z6 II 0x10523e0a, Z7 II 0x1052109e |
| F-165 | Division routine decode corrected to ARM; 96 identical bytes; arithmetic ABI untested |
| F-166 | UI, record and mux callback literal references; runtime registration unproved |
| F-167 | Open Gate exclusive against RAW and Slow Shutter; RAW priority over Slow Shutter, no blanket three-way exclusion in claim mask |
| F-168 | Test inventory incomplete; no new hardware validation; AP-013 still open at this checkpoint |

F-282 is an administrative success/integrity checkpoint (19 unchanged inputs), not empty in the journal. See [encoder evidence](encoder-comparison.md).

## AP-051-R1/R2 and AP-039-R1

| ID | Technical summary |
|---|---|
| F-470 | 485 source files (20/44/421), 729 write candidates, 34 address definitions, 190 installation candidates, 41 shared installation interfaces |
| F-471 | 19 shared symbol-name candidates; names do not establish shared locations |
| F-472 | No cross-project Z6 II address overlap found by bounded scan; indirect references may be missed |
| F-473 | THERMAL → VIDEO_SDK explains minimal AF dependency; no path from four AF roots; original protection mandatory |
| F-474 | 13 historical conflicts retained; distinguish installation from concurrent activation |
| F-476 | COUNT_SLOT: 290 vs 288; INPUT_SLOT: three distinct entries; STATUS_SLOT: 299 vs 1189; no conflict inferred from names |
| F-477 | Z7 II registry has preflight, installation, input, display and capture/timing interfaces; void installation return requires explicit error/rollback design |
| F-478 | 11 common native menu literals in Argus/xioi; shared SDK preferred; complete ABI not verified |
| F-479 | Seven simulated dependency counts (12→10, 17→16, 20→19, 17→15, 16→15, 14→14, 15→15); THERMAL retained; no actual change |
| F-480 | 13 integration contracts proposed; none of 13 conflicts resolved |
| F-482 | 20 targeted source files, six groups, eight native anchors, no missing source candidates |
| F-483 | Argus native button polling and gesture detection; not a complete Hold/Release contract |
| F-484 | Z7 II custom AF area separates geometry, presets and subject provider; port requires native calibration |
| F-485 | Ten native interface requirements; prior AF acceptance contract preserved; zero complete native contracts |

See [conflict audit](../integration/extended-conflict-audit.md) and [AF contract](af-control-contract.md).

## AP-053 and AP-054-R1/R2

| ID | Technical summary |
|---|---|
| F-487 | Clang 21.0.0 produced reproducible ARM32 Thumb ELF32 objects |
| F-488 | Eight synthetic Unicorn cases pass: value, stack and return |
| F-489 | Relocations 10, 47, 48 identified; linker resolution not yet tested at R1 |
| F-490 | ARM ELF linker and objcopy missing at R1 |
| F-492 | Pinned GNU Arm tool distribution added; archive checksum verified |
| F-493 | Compiler objects and linked ELF reproduced; relocations resolved |
| F-494 | 16/16 synthetic cases and 14/14 toolchain checks; successful repeat |
| F-495 | RWX segment warning; native Nikon ABI not validated |
| F-497 | 91 records, 91 individual and 26 cross-cutting questions; acyclic dependencies |
| F-498 | 13 historical conflicts plus ten HDMI hypotheses, 4,095 indexed pairs, no compatibility approval |
| F-499 | Initial list contained no explicit source path for 87 records and directory references for four; documentation defect |
| F-500 | Eleven HDMI stages; historical 2,666 + 640 = 3,306 tests, no new execution |
| F-502 | All 91 proposals have reference matches; no semantic approval |
| F-503 | One unresolved xioi zebra wildcard; alternative Z7 II reference retained |
| F-504 | Focus probe diagnostic only; separate AF model/inference/provider; low-light efficacy, calibration, locale and profile persistence unresolved; NLOG8 is approximation |
| F-505 | Separate HDMI_HFR and HDMI_NLOG_HFR criteria; UHD50p genuine 10-bit N-Log 4:2:2 remains goal |
| F-506 | Four historical HDMI report checksums verified; no rerun |

See [toolchain](../BUILD.md) and [decision matrix](../integration/decision-matrix.md).

## AP-049 and AP-054-R3

| ID | Technical summary |
|---|---|
| F-508 | 2,666 archived results, 640 explicit decoder passes and recorded decoder hash verified; no additional native test |
| F-509 | Thumb MOVW/MOVT signature control passes; zero matching pairs, bounded negative result |
| F-510 | QEMU HDMI model limited to hotplug/register behaviour; physical bandwidth unproved |
| F-511 | 37 zebra text matches; native update, menu, graphics, histogram and config integration references |
| F-512 | Native menu_locale.h resource architecture identified |
| F-513 | 91 proposals retained, ten corrections, eleven HDMI stages |
| F-515 | Eight video references reviewed, all present |
| F-516 | Two xioi zebra implementation headers absent; Z7 II implementation reference preferred |
| F-517 | 36 language slots with text/offset/attribute tables; complete German translation unproved |
| F-518 | RAW geometry accepts 50/59/60 rate codes; not proof of processed HDMI N-Log |
| F-519 | Eight stock HDMI reference requests planned, none measured |
| F-521 | Two producer interface files, seven targeted reviews |
| F-522 | 18 Z7 II callback entries, common dispatcher, conditional atomic replacement, foreign-handler preservation, distinct continuations |
| F-523 | N-Log completion helper handles lifetime, HDMI mask, timeout, integrity/cache; shared recording slot |
| F-524 | Eight RAW rate codes; STABLE_PHASE limited to specific FHD 29.97 geometry |
| F-525 | Native HFR producer and physical HDMI bandwidth remain unverified |
| F-527 | 91 records, eleven groups, 19 corrections, seven extra exact references |
| F-528 | PORT 38, COMBINE 33, NATIVE 3, OWN 11, GATE 6 |
| F-529 | 23 conflict candidates retained, no runtime approval |
| F-530 | DX50p preferred; true 10-bit N-Log 4:2:2, 59.94p secondary; hardware feasibility open |
| F-532 | Zero semantic implementation approvals and new native executions |

See [video research](video-communication.md), [HDMI plan](../hdmi/development-plan.md).

## Isolated development phase

| ID | Technical summary |
|---|---|
| F-533 | Five approved planning documents verified; administrative workspace details withheld |
| F-534 | 91 catalogue records, 23 conflict candidates and eleven HDMI stages retained |
| F-535 | Isolated development approved, actual firmware building and flashing not approved |
| F-536 | Setup copied no upstream source, invoked no compiler and built no firmware |
| F-537 | Argus primary native host reference; xioi card management; Z7 II initialization architecture |
| F-538 | Nine source and five historical evidence references verified |
| F-539 | Synthetic lifecycle model: 9/9 test methods, 128 Boolean combinations |
| F-540 | Unconfirmed rollback retains storage and blocks further activation; no native recovery proof |
| F-542 | Prior evidence and four development-file identities verified before ABI attempt |
| F-543 | Initial ABI attempt stopped at compiler lookup; no new compilation or ABI execution |
| F-544 | Synthetic 32-byte ARM32 ABI, size and offsets checked |
| F-545 | Clang and GNU GCC each 21/21 cases; 42/42 total |
| F-546 | Invalid inputs rejected without callbacks; callee-saved registers, stack, input and boundary checks pass |
| F-547 | Clang emits PREL31 in unwind section, no text relocations; GNU object has no relocations |
| F-548 | Compiler identity newly recorded, not compared to a nonexistent historical checksum |
| F-550 | 14 memory + nine lifecycle methods pass (23 executions) |
| F-551 | 42 prior ABI results verified, not rerun in memory phase |
| F-552 | Argus 8192-byte zero window overlaps scatter sources by 4 and 8128 bytes; total 8132 |
| F-553 | xioi distance 47176 bytes to hypothetical boundary; not a physical budget |
| F-554 | Synthetic ownership, alignment, budgets, W^X, guards, quarantine and stale handles tested |
| F-556 | Synthetic builder created; 24 policy + six reproducibility + 42 linked ABI + 23 regression checks pass |
| F-557 | Clang 170-byte and GNU 140-byte code; one RX LOAD each, no RWX or remaining relocation section |
| F-558 | First build validation stopped at final input-count check due to overwritten bookkeeping variable, not demonstrated hash change |
| F-559 | Build-contract completion deferred pending integrity repair |
| F-560 | Bookkeeping corrected; all 19 input identities retained |
| F-561 | Corrected build validation: 95/95 checks, with prior artifacts reused |
| F-562 | Four archived ELF artifacts verified; no recompilation, no RWX or linked relocation sections |
| F-563 | Synthetic build contract completed, not native build approval |
| F-565 | Integrated synthetic loader, two approved test payloads |
| F-566 | 16 loader + 23 regression methods (39 executions) |
| F-567 | Synthetic container checks, allowlist, reservation and ARM32 execution |
| F-568 | Initialization failure quarantines retained state and blocks activation |
| F-570 | 18 transaction + 16 loader + 23 core methods (57 executions) |
| F-571 | Journal rollback preserves foreign handlers; uncertain references keep storage reserved; quarantine blocks activation |
| F-572 | Seven synthetic foundation steps completed; native foundation not completed |

The remaining checkpoint-only IDs F-475, F-481, F-486, F-491, F-496, F-501, F-507, F-514, F-520, F-526, F-531, F-541, F-549, F-555, F-564, F-569 and F-573 record repeated identity checks (12 protected documents, 19 firmware inputs, 11 upstream revisions, seven tool identities where applicable). Private journal sizes and operational metadata are withheld. These are not new independent discoveries.

D02-R1 has a complete execution summary and selection examples but no later numbered evaluation in this snapshot. It is documented under its package ID without inventing a finding number.

[Development validation](../validation/synthetic-development.md) · [Delta audit](delta-audit.md)

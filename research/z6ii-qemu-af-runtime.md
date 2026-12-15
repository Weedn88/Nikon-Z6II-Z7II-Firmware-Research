# Z6 II C1.70 — Linux QEMU runtime research (D11-R3E–R3L)

Research date: 2026-12-15. **Z6 II only**; no Z7 II or first-generation Z6 address or behaviour transfer is implied. This is a new runtime evidence supplement to the historical AP programme, not an independent rerun of it.

## Scope and reproducibility

The original Z6 II C1.70 firmware was booted in the Dual EXPEED 6 model of [abaeyens/qemu-expeed](https://github.com/abaeyens/qemu-expeed/tree/2a29e303ead1888c52a3b2e3fcb9c70c4cb2e209), pinned at `2a29e303ead1888c52a3b2e3fcb9c70c4cb2e209`. QEMU 9.1.0, x86 Linux/Podman and gdb-multiarch were used. The exact GDB version is not established by the available logs. Four ARM CPU threads were accessible; a master CPU was distinguished by matching its idle-loop bytes. The emulated camera display and menu were accessible. This does not establish a complete camera boot on physical hardware, a functioning optical AF loop, or boot of project-modified firmware.

| Input | SHA-256 |
|---|---|
| Nikon Z6 II C1.70 update (Z6_2_0170.bin) | `5a9640b4c07abe1ecbf5a52655cbec6b893bba045bb2a1a1d21055b9f8f9d06d` |
| Extracted master component eg1850_mas_01700 | `bb83613121f843d65101da936d942acdc513d86dbd3abc26259d0d870d03f5d4` |

Master image analysis base: 0x10020000. Selected native interface anchors below are documented for research reproducibility only, not a complete native map or patch.

## 1. Debugger handover

The original interactive boot helper retains its batch GDB session after its terminal virtual-time pause and retains QMP for screenshots. A second debugger encountered packet timeouts; a second QMP connection did not receive a greeting. A local derivative of the launcher was made to detach the boot GDB, wait for its exit and close the original QMP connection before interactive handover. The subsequent runtime sessions demonstrated successful GDB access and QMP greetings. No QEMU binary rebuild or Nikon firmware modification was required for this launcher change. Old simultaneous GDB sessions can recreate the connection conflict; use a single debugger and clean detach. Socket paths are per-run.

## 2. Native property interface

| Selected anchor / ID | Interpretation | Evidence |
|---|---|---|
| 0x1063F9E8 → 0x103F7BD0 | Getter veneer and implementation; ID in R0, returned value in R0 | Static branch and native read observations |
| 0x1063F9F4 → 0x103F7C98 | Setter veneer and implementation; ID in R0, value in R1 | Static branch and native write observation |
| 0x056B | Photo focus-mode property | Static comparisons with 1 and 2; runtime value 2 |
| 0x056C | Photo AF-area property | Static analysis; runtime write with value 4 |
| 0x058A / 0x058B | Photo area submode properties for main values 4 / 6 | Static |
| 0x0C2A / 0x0C3B / 0x0C3C | Corresponding movie-area candidates | Static only; no movie runtime validation |
| 0x10604BE6 | Combined photo AF-area selection helper | Static decoding and observed call path |

Addresses shown are normalized instruction addresses, not callable Thumb pointers. The observed register interface is not a validated independent-call ABI or task-context contract. No arbitrary native service call was made in these runs.

D11-R3G: live code checks passed. A native focus read returned 2 (consistent with the AF-C working interpretation, but not independent confirmation of the displayed mode); a natural area setter call received ID 0x056C, value 4, with submode 2 present in the caller's register. Return R0 was 1. The dedicated area read breakpoint did not fire. This establishes an observed setter return value of 1, conventionally interpreted as success, not persistent application of either value, not submode write success, and not that the requested Single-point AF was selected. AF-S=1 is the working interpretation of earlier menu-phase/static evidence; the user reported MF display uncertainty. Value 0 remains unassigned here. Configured focus and effective optical focus state must remain distinct.

## 3. Native area table

D11-R3H read the table at 0x1095A99C (pointer literal 0x1060A3B8) from live guest memory and compared all 120 bytes with the original component: exact match. The nine records have 12-byte stride (resource ID, auxiliary word, combined value; index 0 is not included in the nine selection records). The helper splits the combined value into quotient and remainder by 100. For main values 4 and 6 it has an additional property write path.

| Index | Combined | Main | Sub | Resource | Aux |
|---:|---:|---:|---:|---|---|
| 1 | 100 | 1 | 0 | 0x10B3 | 0x347 |
| 2 | 300 | 3 | 0 | 0x10B9 | 0x6D0 |
| 3 | 400 | 4 | 0 | 0x10B7 | 0x6D1 |
| 4 | 401 | 4 | 1 | 0x159B | 0x804 |
| 5 | 402 | 4 | 2 | 0x159E | 0x805 |
| 6 | 200 | 2 | 0 | 0x10B5 | 0x6CF |
| 7 | 600 | 6 | 0 | 0x10B1 | 0x348 |
| 8 | 601 | 6 | 1 | 0x1553 | 0x801 |
| 9 | 602 | 6 | 2 | 0x1555 | 0x802 |

The active menu table count was zero at snapshot time. This is not evidence that no area modes exist. The available-mode builder contains conditional availability checks. The resource labels and the tracking state/activation/cancellation are not resolved. No numeric combination is approved as a 3D-tracking value. The Z6 II's native subject-tracking feature must not be equated to Z8 3D tracking.

### Integration-relevant control-flow details

The following additional anchors are retained because they help locate a safe native integration path (D11-R3F/R3G static and runtime records). These are findings, not copied firmware instructions.

| Anchor | Role and restriction |
|---|---|
| 0x1058524C / 0x10585264 / 0x1058527C | Stock predicates for the low byte of focus property 0x056B being 0 / 2 / 1 respectively. The value 2 was observed at the first predicate's post-getter site 0x10585258. |
| 0x10604BF8 / 0x10604BFC | Main area setter call and immediate return inside the combined selection helper; observed ID 0x056C, value 4, pending submode 2, return 1. This return precedes the additional submode write. |
| 0x1060A06A | Focus-dependent area normalization/lookup. **Not a read-only getter:** it can write area value 1 for focus/area combinations (2,0) and (1,2). Do not use for a side-effect-free snapshot. |
| 0x1060A0FA / 0x1060A1D8 | Native selection routine and its call to the combined helper, followed by a fresh lookup and update path. Candidate context to investigate; not an approved hook. |
| 0x1060A1F8 / 0x1060A248 | Menu record construction and conditional available-mode list builder. |
| 0x1060A148 | Dedicated post-getter area observation site; no hit in D11-R3G. |

The combined selection helper has separate main-mode and submode write paths: main 4 selects 0x058A, main 6 selects 0x058B. Its complete return contract is not established; verify each resulting property independently rather than treating the first setter return as atomic success. A reversible override must snapshot the relevant submode as well as the main area and focus mode. The table record layout is resource ID at byte offset 0 (16-bit), auxiliary value at offset 4 (32-bit), combined value at offset 8 (32-bit), stride 12. These offsets are the observed extraction format, not a validated general menu ABI.

The active menu state and two working table pointers observed in D11-R3H were 0xC1824590, 0xC1824BAC and 0xC1824A9C respectively (pointer literals at 0x1060A3AC, 0x1060A3B0 and 0x1060A3B4). The zero active count means they cannot yet supply a verified tracking-mode selection. No patch point, injection address or physical AF behaviour is inferred from these observations.

## 4. Dynamically verified AF-ON and Fn1 input states

D11-R3L used the Ex-MCU status location already referenced by the pinned emulator project's Z6 II test payload header and DOOM input implementation. The emulator's keyboard mapping sends A for AF-ON and F for Fn1. QMP sent key-down/up events; GDB took five-word guest memory snapshots without hardware breakpoints. Two baseline snapshots, two AF-ON press/release cycles and an independent Fn1 cycle were completed.

Status base **0xC25D6FC0**:

| Button | Word | Mask | Bit | Polarity | Evidence |
|---|---:|---|---:|---|---|
| AF-ON | 0 | 0x00200000 | 21 | Active high | Two dynamic cycles; unique candidate among 160 bits |
| Fn1 | 0 | 0x00004000 | 14 | Active high | Dynamic independent control cycle |
| Fn2 | 2 | 0x00004000 | 14 | Source reference only | Not separately tested |

| Phase | Word 0 |
|---|---|
| BASE1 | 0x00020200 |
| BASE2 | 0x00020200 |
| A_DOWN1 | 0x00220200 |
| A_UP1 | 0x00020200 |
| A_DOWN2 | 0x00220200 |
| A_UP2 | 0x00020200 |
| F_DOWN | 0x00024200 |
| F_UP | 0x00020200 |

Words 1–4 were zero throughout these snapshots. Exactly one tested bit matched the AF-ON sequence and remained unchanged during Fn1. This validates emulated guest status sampling, not physical hardware timing, every button assignment, native focus activation or a complete Hold/Release implementation. Both keys were released at the end.

## 5. Negative results and methodological corrections

- D11-R3I: the candidate general dispatcher at 0x10228B10 reached callback 0x103EBC13 (index 14, mask 0x4000) 21 times during the AF-ON-labelled phase and 16 times in a no-key control phase. Its periodic occurrence is not sufficient to identify an AF-ON-specific hook. Entries beyond the demonstrated callback indices are not an established 32-entry function table.
- D11-R3J/R3K: the existing physical query candidate 0x1022CE23 resolves a key index through tables to a single state bit. Seven snapshots with A and F down/up showed no change for keys 0x58, 0x59, 0x5A, 0x5C; the shared register remained 0x43C9 at 0x04282014. This is negative evidence for this QEMU input path, not disproof of Argus behaviour on real hardware.
- Generic property-entry breakpoints made interactive operation very slow. Targeted one-shot callsite measurements and automated QMP/GDB snapshots reduced interference. Menu selection alone was unreliable; do not infer mode acceptance from user input alone.

## 6. Integration boundary and continuation

The existing isolated ARM32 Hold/Release state machine and port are separate from these stock runtime findings. Reuse the existing implementation rather than rebuilding the state machine. The new status-bit evidence advances N01 (emulated guest key-state sampling); the observed getter/setter paths advance N03/N04 only partially. The AF01–AF10 complete native acceptance cases and task/ABI contract remain unvalidated.

Next steps as of R3L: resolve labels and actual subject-tracking start/cancel behaviour; establish safe native task context and permitted call ABI; read back both focus and area/submode after writes; integrate press/release with ownership, cancellation and native AF fallback; exercise a RAM-only payload in QEMU before a modified-image experiment. Preserve the earlier restoration requirements across profile changes, failed operations and repeated input. No own modified camera firmware, actual optical tracking, physical recovery or flash authorization is established. Recovery remains a separate hardware release gate; this research is not an installable firmware.

## Evidence register (private originals; not distributed)

| Package | Evidence |
|---|---|
| D11-R3E / FIX2 | Runtime trace preparation, debugger process/socket diagnosis and successful handover |
| D11-R3F | Native AF static inspection; original component hash check |
| D11-R3G | STATIC and RUNTIME records; observed AF read and area setter return |
| D11-R3H | Live table comparison, active count, dispatcher candidate |
| D11-R3I | Input callback trace with negative control |
| D11-R3J | GPIO query and QEMU key implementation inspection |
| D11-R3K | Seven automated snapshots; negative GPIO result |
| D11-R3L | Eight Ex-MCU status snapshots; unique AF-ON bit and Fn1 control |

This supplement summarizes the supplied Linux records; it does not distribute raw logs, Nikon code, full disassembly, private machine paths, executable artifacts or patch files. Historical counts and original report identifiers remain unchanged.

## Subsequent RAM-module milestone (D11-R3O)

The later VM delta audit contains a manifest-matching accepted QEMU summary (retained in D11-R3Q) reporting execution of an own RAM module query and return from the original Nikon getter, with stock inputs unchanged. This is a new recorded native-call observation in the stock EXPEED guest, not a new firmware boot or verification of a general native call ABI. The full raw trace was not exported. No live execution of the project-owned R3Q reversible write probe is recorded in this audit. This does not negate the earlier natural stock setter call observed in R3G. See [module progression and evidence limits](../validation/z6ii-native-module-d11.md). The numeric AF map and input findings above remain unchanged.

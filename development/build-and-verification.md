# Build and verification reference

The private reconstruction export provides build argument records, declared interfaces and selected assertions, not a complete build recipe. Exact source, linker script bodies, all fixture bytes and full call/return paths remain necessary for exact reproduction. No firmware is distributed or built by this document.

## Recorded toolchain and build configuration

The isolated ARM32/RAM module branch uses Clang with ARM bare-metal target and Cortex-A15, Thumb, soft-float, no FPU, no vectorization/SLP vectorization, C11, optimization O2, Wall/Wextra/Werror, freestanding, no builtin, stack protector or unwind tables; PIC and hidden visibility for the R3V objects. The integer-only options correct a prior Unicorn replay issue; not proof of actual EXPEED FPU limits. Host C checks use C11/O2 and the same warning discipline, not the ARM target flags.

GNU Arm embedded binary tools from xPack GCC 14.2.1-1.1 were pinned in earlier evidence. R3V link records specify fatal warnings, no undefined symbols, no build ID, non-executable stack, 4096 maximum page size, a project linker script and a parameterized analysis base. Two analysis bases 0x20010000 and 0x30010000 produce matching reported task binary SHA-256 8dfc6a97a8620a25c7753ee0258a884bbbdb8086ff3bdbb631aafa9a2fb76b0c, zero recorded relocations, 1,980 bytes. This is a position-independence test, not permission to load there on a physical camera. The latest four source units are task entry/core and hold entry/probe; linker script and exact source are intentionally not included. Earlier stock guest runs used QEMU 9.1.0 at pinned qemu-expeed revision 2a29e303ead1888c52a3b2e3fcb9c70c4cb2e209.

## Behavioral acceptance specification

These are selected independently worded expected behaviors derived from the exported contracts and test families. They are not a complete reproduction of the original test suite, nor newly executed tests.

| Case | Stimulus | Required observation |
|---|---|---|
| Hook sharing | Multiple observers, two competing overrides | Deterministic order, reject second override, native fallback no more than once |
| Stale handler | Foreign replacement after installation | Preserve foreign handler; no unsafe unload |
| Property transaction | Valid changes then release | Save original/revision, apply, restore owned changes once |
| Foreign write / ABA | Change revision during hold even when value returns | Do not restore stale snapshot; conflict or quarantine |
| Queue overflow / lost release | Event stream exceeds bound or physical sample contradicts predicted hold | Abort safely; block on uncertain cleanup |
| Settings | Commit with stale generation or invalid choice | Reject without replacing valid state |
| Damaged settings slot | One corrupt generation | Recover valid generation under degraded policy; no silent automatic repair |
| Frame lease | Context change, expired token, invalid extent | Reject stale/invalid access; enforce retention bound |
| DMA | Active transfer or ambiguous stop | No free/reuse; quarantine on uncertainty |
| Protection | Stale/unknown/unsafe sample or competing budget | Deny; cancel owned work in reverse order when tripped; explicit fresh rearm |
| Raw packet | Invalid length, padding, trailing compressed data | Reject; verify active sample integrity and bounded decode |
| Timeline | Sequence gap or invalid timestamp | Account missing frames, reject invalid timing rather than fabricate cadence |
| AF initially held | Start with AF-ON already down | Ignore until neutral; no accidental override |
| AF repeated press | Down/down/hold/release | Preserve first snapshot and restore exactly once |
| AF competing change | Context/profile change or overlapping key | No stale restoration or handoff without neutral |
| AF write failure | No effect or unknown/partial result | Distinguish outcomes; quarantine unknown state without automatic retry |
| Native guest probe | Original getter return, then prepared area change/restore | Independent readback of relevant fields; unchanged unrelated fields; matching intermediate state before restoration |
| Task experiment | AF-ON then Fn1 cycle in disposable guest | Bounded completion and recorded events/task identity; investigate failures, not proof of production task ownership |

Historical tests remain separately scoped: D10-R8 reconciles 1,870 methods; D11-R3C adds 56 C cases; R3M/R3O-FIX1/R3Q report 52 more methods, not merged into reconciled identities. R3V reports six new host cases and eight regressions, zero ARM32 mock executions. Do not sum these into a new unique inventory without full identity reconciliation. The reconstruction export was checked for internal integrity, not test re-execution.

## Missing for independent reproducibility

Full dependency lock for all own sources, exact layout/offset tests, linker script semantics, representative deterministic fixtures for every feature, end-to-end integration of the resource coordinator, native task/generation provider, tested actual AF activation and placement/initialization remain incomplete or unexported. The supplied filtered records cannot prove bit-exact equivalence or replace the original private tests. A reimplementation should be compared against the original recorded contracts and run independently before any claim of equivalence.

## Independent reconstruction checks (v0.12.1)

Re-evaluated the private reconstruction export dated 2026-12-15 16:42:03 CET, without executing extracted code. All 351 manifest hashes match, ZIP CRC checking found no error, and all 899 module-index and 114 evidence-index references resolve. The 114 evidence-index entries refer to 79 distinct evidence files. No duplicate (root,path) record exists. Selected root inventories contain 139, 234, 258 and 268 files, respectively; successive inventories add 95, 24 and 10 paths with no removals or changed hashes in their common subset. This is not a full-tree comparison or an atomic snapshot.

An independently written synthetic C layout model was checked with Clang targeting ARM bare metal, Cortex-A15, Thumb, soft-float and C11. Ten compile-time assertions passed (32-bit pointers, eight structure sizes and module-state alignment). The model uses only field widths, counts and nested structure relationships, not original function bodies. Results:

| Own structure | Calculated ARM32 bytes |
|---|---:|
| AF core state | 120 |
| Native adapter | 220 |
| Module state | 224 |
| Module call | 44 |
| Module result | 32 |
| Hold probe report | 64 |
| Write probe report | 76 |
| Task report | 640 |

Module-state alignment: 4 bytes. The module descriptor's call/result/state/alignment values (44/32/224/4) and R3V report size (640) agree with the calculations. This validates a synthetic aggregate layout, not all field offsets, enum representation, original linker output, or Nikon's native ABI. No original module was rebuilt or run.

The R3O-FIX1 A/B replay records contain the same 14 distinct passing case names, yielding 28 recorded executions, not 28 new methods. The R3V A/B ELF metadata record identical task-payload hashes and zero relocations; the binary itself is not in this export. The task build records identify four Thumb C units and the two analysis bases. Full live write/readback and task execution evidence, original linker scripts, test fixtures and complete semantic contracts remain necessary for independent equivalence.

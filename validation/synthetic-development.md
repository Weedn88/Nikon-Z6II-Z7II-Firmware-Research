# Isolated development evidence: D01 and D02-R1

This phase follows approval of the planning documents. The target remains Nikon Z6 II C1.70. It reports private synthetic development, not a combined Nikon firmware implementation. No source, test programs, executable modules or firmware are distributed. See [delta audit](../research/delta-audit.md) for the actual report inventory.

## Lifecycle and ABI (D01-R1–R3-R1)

D01-R1 verified five approved planning documents and retained all 91 feature records, 23 conflict candidates and eleven HDMI stages. Approval covers isolated development, not firmware package creation or flashing. D01-R2 selected Argus as the primary native host reference, xioi for card support and Z7 II for initialization/failure-handling architecture. Nine source references and five prior evidence references were verified. This is a reference selection, not approval of a physical placement or native ABI.

The own lifecycle model covers no module, invalid module, ABI mismatch, allocation failure, prepare failure, successful entry, confirmed and unconfirmed rollback, and an exhaustive Boolean scenario method (128 combinations). All nine methods pass. If rollback cannot be proved, retain referenced memory and inhibit further activation. A retained allocation is not itself recovery.

D01-R3 initially stopped before compilation: the compiler lookup assumption was invalid. D01-R3-R1 corrected lookup and separately recorded the compiler identity. The synthetic versioned ARM32 structure has 32 bytes and checked field offsets; it deliberately does not use a native Nikon target contract.

| Synthetic ABI case | Clang | GNU GCC |
|---|---:|---:|
| Valid, zero, maximum and extra available input (4) | 4/4 | 4/4 |
| Null/unaligned API or output pointers (4) | 4/4 | 4/4 |
| Short available region and boundary-short region (2) | 2/2 | 2/2 |
| Wrong magic/version; too-small/too-large declared size (4) | 4/4 | 4/4 |
| Native target rejected, unknown/missing capability, reserved nonzero (4) | 4/4 | 4/4 |
| Null callback, null/unaligned context (3) | 3/3 | 3/3 |
| Total | 21/21 | 21/21 |

All 42 cases passed. Records include expected/actual status, callback count, output, callee-saved register preservation, stack preservation, controlled return and unchanged input structure. Invalid inputs must not call callbacks. Clang emitted R_ARM_PREL31 in the unwind section but no text relocation; the GNU test object had no relocations. These are synthetic ARM32 Unicorn tests; no native camera function executed. The compiler versions were Clang 21.0.0 and GNU Arm GCC 14.2.1.

## Memory and placement (D01-R4)

Fourteen synthetic memory test methods and nine lifecycle regression methods pass (23 executions). Memory checks include address limits, alignment, exact end, first-fit allocation, ownership, capacity, detach, guard ranges, sealing, invalid owner, immutability on failure, stale reservation identifiers and quarantine. W^X is a model policy, not a demonstrated camera MMU permission.

| Candidate | Static evidence | Decision |
|---|---|---|
| Argus | 8192-byte all-zero window from 0x12498300 to 0x1249a300 (exclusive); 4 and 8128 bytes intersect two stock scatter copy sources, total 8132 | Blocked pending ownership proof |
| xioi | Append point 0x125147b8; arithmetic distance to hypothetical 0x12520000 boundary 47176 bytes | Blocked pending physical mapping proof |

Zero-filled ROM bytes are not proof of free runtime storage. Neither candidate is approved; no physical RAM budget or native host size has been verified. The 42 earlier ABI records were verified without rerunning them.

## Synthetic build and recovery of validation (D01-R5/R5-R1)

The first run produced four linked ELF artifacts from two repeat builds, with four compiler invocations. Both compiler variants were reproducible: object, linked ELF and extracted binary form six artifact pairs. Code sizes were 170 bytes (Clang) and 140 bytes (GNU). Each linked output has one read/execute LOAD segment, no writable/executable LOAD segment and no remaining relocation section. This addresses the earlier AP-053 RWX warning only for these new synthetic artifacts.

The initial run stopped at the final integrity check: a bookkeeping variable for the input set had been overwritten by negative-policy test data. This was not a demonstrated firmware checksum mismatch. The correction verified the archived outputs, fixed bookkeeping and repeated validation without recompiling. The four saved record arrays from the original run and correction are identical; they must not be added as independent experiments.

| Recorded check family | Passed |
|---|---:|
| Negative build/policy checks | 24/24 |
| Reproducible artifact pairs | 6/6 |
| Linked ARM32 ABI cases | 42/42 |
| Lifecycle regression methods | 9/9 |
| Memory regression methods | 14/14 |
| Total checks (mixed types) | 95/95 |

Eight negative cases reject unsupported native-module, firmware or flash operations, invalid targets, invalid path forms and invalid argument counts. Sixteen additional cases reject altered authorization, policy and phase state. These checks constrain the own synthetic builder; they do not prove a secure native loader, package-signing mechanism or camera boot. The original 42 ABI rows are retained separately from the linked cases.

## Integrated synthetic loader (D01-R6)

Two explicitly approved synthetic ARM32 payloads are used. Sixteen integration test methods cover valid compiler variants, absent module, duplicate activation, malformed/truncated/oversized container, incorrect length, corrupt digest or payload, unauthorized payload, invalid placement, exhausted memory, callback fault, entry failure and quarantine inhibition. All 16 pass; the 23 core regression methods also pass (39 method executions). The 42 prior linked-ABI records were verified, not rerun in this phase.

The model checks payload identity and reservation before execution. It does not process runtime relocations, establish Nikon module format, or demonstrate native callback quiescence. It is not a native firmware loader.

## Transaction model (D01-R7)

Eighteen transaction methods pass: success, preflight conflict, duplicate slot, second-install failure, task-start failure, task-stop failure, busy callback/task, foreign hook/task, entry exception/uncertainty, clean failure and retry, untracked reference, resource release failure, two compiler integration cases and ARM32 failure integration. Sixteen loader and 23 core regression methods also pass (57 executions). These totals include repeated test families.

A journal records ownership and reverses only changes it can prove it owns. Unexpected handlers are preserved; unconfirmed cleanup retains memory and blocks further activation. No native rollback, physical recovery or host placement has been validated. All seven synthetic D01 steps are complete; the native foundation is not complete.

## Feature planning registry (D02-R1)

The existing catalogue, priorities and dependency graph are unchanged. The registry uses a mandatory planning baseline of 16 records, preserving 23 conflict candidates. Eleven methods include all 91 single selections and all 4,095 unordered pair selections (4,186 selection cases), deterministic ordering, baseline, dependency-induced conflict, exclusion of required nodes, invalid graph/conflict, unknown feature and full catalogue. Two CLI checks pass (valid request and invalid request rejection).

| Example | Requested | Resolved | Conflict candidates flagged |
|---|---:|---:|---:|
| Baseline | 0 | 16 | 0 |
| AF controls | 4 | 21 | 0 |
| Photo | 4 | 20 | 0 |
| HDMI N-Log HFR | 1 | 18 | 0 |
| Extended video | 4 | 21 | 5 |
| Complete research | 91 | 91 | 23 |

The extended-video plan flags HDMI HFR/Open Gate, HDMI N-Log HFR/RAW12, HDMI N-Log HFR/Waveform, Open Gate/RAW12 and Open Gate/Waveform. Zero flagged candidates in another plan is not evidence of compatibility. Unlike AP-054's indexed pairs, D02-R1 exercises the selection algorithm across all pair requests, not actual feature combinations.

## Evidence boundary

The snapshot ends at D02-R1 (next planned step D02-R2 shared hook management). No native activation, native module, combined firmware image, own QEMU boot or hardware test is established. Source rights, physical mapping, native ABI, protection and recovery remain independent gates. Future QEMU documentation must distinguish image identity, emulator revision, modeled/stubbed devices, boot milestone, test assertions, failures and unsupported hardware behavior. QEMU cannot replace physical HDMI, resource or recovery measurements.

[Build research](../BUILD.md) · [Validation gates](gates-and-requirements.md) · [Roadmap](../ROADMAP.md)

## Later development record

The scope above is historical (D01–D02-R1). See [D02-R2–D11-R3D continuation](z6ii-development-d02-d11.md) for subsequent staged implementation and test reconciliation, and [D11 stock QEMU evidence](../research/z6ii-qemu-af-runtime.md) for the later original-firmware measurements. Neither establishes a combined native firmware release.

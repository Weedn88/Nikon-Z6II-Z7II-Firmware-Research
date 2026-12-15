# Z6 II C1.70 native AF module reconstruction

This document records project-owned interface design facts, not original Nikon code. Target mapping and confidence levels are in [stock QEMU runtime research](../research/z6ii-qemu-af-runtime.md). Evidence of the initial own module is in [D11-R3M–R3Q](../validation/z6ii-native-module-d11.md).

## Native adapter

For the specific stock master image identified in the runtime report, the recorded Thumb entry candidates are getter 0x1063F9E9, setter 0x1063F9F5, combined area helper 0x10604BE7. The emulated key status word is at 0xC25D6FC0, AF-ON mask 0x00200000, Fn1 mask 0x00004000. Photo focus property 0x056B, area 0x056C, remembered submodes 0x058A (main 4) and 0x058B (main 6). No menu-label or Z8 3D algorithm inference follows from these numbers.

Own backend state records the focus mode, primary area and both remembered submodes; unknown values, including focus zero, are not modified. The logical area enum in the isolated AF core is not a native numeric mapping. Separate native getter observations from full ABI proof. Combined-setter one-argument use and mode setter return semantics were candidate contracts; each actual change needs readback. A native generation covering all relevant writes and verified task exclusion are missing.

## AF core interface

The existing C core is designed around initialization with backend and two bindings, observation of button/down/sequence, deferred service with held mask and live-view/ready flags, and close. Backend reads return a value/revision pair; compare-and-write has outcomes success, no effect, unknown (-1). Each journal entry retains key, previous and installed value/revision. Core states: idle, active, closed, quarantine, invalid. Button identities AF_ON=1, AF_FN1=2 are own logical values, not Nikon IDs. Preserve first snapshot on repeated press; ignore initially held key until neutral; no handoff without neutral; restore once only if ownership retained. Context loss, lost release, overlapping requests, revision failure or partial unknown effect must be handled without corrupting new profile state.

## Own module query ABI (R3O-FIX1)

Declared magic 0x5A364D31, version 1, target 0x01700062. Commands query=0, init=1, tick=2, close=3, status=4. The call record carries magic/ABI/size/target/command, state pointer and size, backend operations pointer, config pointer, photo and ready flags. Result carries ABI/target/state bytes/alignment/AF state/journal count/uncertain/abort pending. The recorded descriptor values are [1513508145,1,24117346,44,32,224,4]: magic, version, target, call size, result size, state size and state alignment. An independent synthetic ARM32 layout check confirms the four size/alignment values; actual binary interoperability still requires exact field-offset and execution tests. Entry Thumb offset 1. This is an own ABI, not a Nikon service ABI. Extracted declarations alone do not prove exact compiled field offsets or packing. See the [independent reconstruction checks](build-and-verification.md#independent-reconstruction-checks-v0121). The earlier module is 4,124 bytes with position independence tested at two analysis bases, not approved native placement.

## Subsequent probes

| Stage | Design | Evidence boundary |
|---|---|---|
| R3Q | Disposable guest baseline tuple [1,6,0,1]; 601 → 602 → 601; restore only matching intermediate state | Prepared in R3Q; subsequent R3V summary reports prior QEMU native write confirmed, but the raw trace and exact readbacks are absent here |
| R3S | Scheduled polling of AF-ON/Fn1; expected sequence 601 → 602 → 601 → 602 → 601; 1,008-byte probe | Contract available; no independently evaluated live result in this export |
| R3V | Own T-Kernel task probe; initial idle bootstrap, 100 ms interval, at most 400 polls, priority 100, stack 65,536 bytes, report 640 bytes | Staged, six new host cases and eight host regression cases reported; zero ARM32 mock executions at this stage; task context and revision provider remain unverified |

The R3V task contract identifies the pinned [upstream task ABI header](https://github.com/abaeyens/qemu-expeed/blob/2a29e303ead1888c52a3b2e3fcb9c70c4cb2e209/programs/z6ii/z6ii.h), blob identity 017efd64302b5f2af959dec55d5e3fefe769af0c. It records no stock task suspension and no native revision provider. Test parameters are experiment configuration only, not a production scheduler prescription. The 1,980-byte own task payload has matching recorded binary hashes at both analysis bases and zero recorded relocations. Its live execution is pending in the audited summary. No native task safety, real optical AF, combined image or physical flash is established.

The hold probe's own phases are new, armed, held, done, failed. Reports preserve owner, cycle and call counts and before/after five-word samples. The write probe reports baseline mismatch, no effect, unexpected change, restore mismatch, pass or unstable input; before/change/restore snapshots are separate. These distinctions must survive any independent reimplementation.

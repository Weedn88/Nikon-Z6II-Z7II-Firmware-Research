# Offline configuration planning

This publication documents a planning system; it does not distribute a builder, executable module or firmware. AP-034 implemented and tested a dependency resolver privately. The recorded catalogue had 91 unique IDs, no unknown dependencies and no cycles. The resolver adds mandatory foundations, walks transitive dependencies once, and returns a topological ordering. Explicit errors are used for unknown nodes and cycles.

## Recorded profile comparison

| Profile | Requested | Current resolved | Proposed conditional SDK policy |
|---|---:|---:|---:|
| ESSENTIAL | 9 | 25 | 24 |
| PHOTO | 47 | 64 | 64 |
| CINEMA | 19 | 35 | 35 |
| COMPLETE_RESEARCH | 75 | 91 | 91 |
| CUSTOM (empty) | 0 | 16 | 12 |

The proposed policy distinguishes nine universal foundations, six conditional SDKs and one universal thermal safety requirement. Dependencies can still bring in conditional SDKs, so the minimum is not simply ten records. Current profiles were unchanged; the proposal was simulated only.

| Custom example | Requested | Current resolved | Proposal |
|---|---:|---:|---:|
| AF Hold/Release | 1 | 18 | 17 |
| Photography controls | 6 | 22 | 21 |
| AF models | 4 | 20 | 17 |
| Basic video | 2 | 18 | 14 |
| HDMI N-Log HFR | 2 | 18 | 15 |

The minimal AF example still resolves VIDEO_SDK. This dependency requires semantic review, not automatic deletion. Counts include research/infrastructure records; they do not represent compiled modules, executable size or memory consumption. All examples remained blocked from actual build approval.

## Toolchain state

At the earlier AP-031 checkpoint, synthetic ARM32 and Thumb object-generation checks passed; target linking and binary-tool validation were then outstanding. AP-053 subsequently addressed those synthetic tool blockers (see below). Synthetic target objects and native execution harnesses do not prove linked-module ABI compatibility.

Before integration, validate target linker and relocation handling, module format, native ABI, hook ownership, resource budget and recovery gates. Keep source review and deployment authorization separate.

## Synthetic target validation (AP-053-R1/R2)

The target compiler produced byte-identical ARM32 Thumb ELF objects (ARMv7-A, soft-float test target). R1 passed eight standalone Unicorn cases and identified two missing tools (ARM ELF linker and objcopy). R2 supplied pinned GNU Arm binary tools from xPack GNU Arm Embedded GCC 14.2.1-1.1 and repeated the same test. The distribution checksum was verified; seven tool executable identities were recorded privately. Eight standalone and eight linked synthetic executions passed, including expected return values, stack restoration and controlled return. Linked ELF files were reproducible; cross-object call and data relocations were resolved, and objcopy extraction matched the ELF text section. All 14 synthetic readiness checks passed, and a repeat run reproduced the result. These are not 32 independent test designs. GNU GCC itself was not functionally tested.

The linker emitted an RWX load-segment warning. A real module requires its own segment-permission, MMU/cache, relocation, ABI and lifetime checks. The synthetic result closes the missing-tool blockers only, not G03 in full. No reference implementation or Nikon firmware was compiled.

See [implementation selection](integration/decision-matrix.md).

### Experimental scope and later synthetic development

The eight standalone cases exercise synthetic integer operations with zero, ordinary, mixed-pattern and boundary input values (including unsigned wraparound). The linked cases repeat those inputs with cross-object calls and a data object. Three ARM ELF relocation entries were observed in the cross-object test: offsets 4, 8 and 12, relocation types 10, 47 and 48 respectively. The GNU linker and objcopy version was 2.43.1.20241119. Tool distribution version and target architecture are scientific provenance; private host details and operational commands are not reproduced.

The repeated results establish deterministic object and linked-ELF output for this test setup, correct selected return/stack behaviour, and matching binary section extraction. The two R2 arrays and corresponding 11 artifact hashes match. They do not establish native Nikon calling conventions, complete register preservation, actual module permissions or real cache/MMU behaviour.

The later D01 synthetic work validates two compilers with 42 synthetic ABI cases, a linked build, an integrated loader and a transaction model. The D01-R5 test ELFs have RX load segments and no RWX load segments; that addresses the earlier warning only in the new synthetic build. Native permissions and module ABI remain open. See [synthetic development evidence](validation/synthetic-development.md).

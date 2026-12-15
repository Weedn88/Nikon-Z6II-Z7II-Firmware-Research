# Host, loader and extension ABI

AP-005 through AP-007, AP-017 and AP-035 compared Z62-Argus, xioi's Z6 II firmware patch and Z7 II Extensions. Huginn was examined as a binary reference rather than a preferred source base. The projects are related, not independent replications of every feature. Argus identifies the Z7 II work as a porting foundation.

## Comparative observations

| Item | Argus | xioi | Z7 II Extensions |
|---|---|---|---|
| Target | Z6 II | Z6 II | Z7 II |
| Recorded host source length | 176 lines | 164 lines | 424 lines |
| ABI version label | 1 | 1 | 1 |
| Observed ARM32 API structure size | 16 bytes | 12 bytes | 20 bytes |
| Camera-mode query | Present | Absent in examined API | Present |
| Module search | B: | B:, then A: | SD and CFexpress paths |

The Argus and xioi module linker scripts were byte-identical. Their normalized line similarity was high in the examined entry and platform files; similarity is not functional equivalence. API structure size, target identity, calling conventions and initialization semantics require explicit adaptation. Native pointers cannot be copied between models on the basis of names alone.

AP-017 recorded three Z6 II module specimens:

| Reference | File bytes | Image bytes | BSS bytes | Relocations | Image + BSS |
|---|---:|---:|---:|---:|---:|
| Argus | 323,240 | 323,072 | 657,448 | 26 | 980,520 |
| xioi | 33,772 | 33,664 | 12,680 | 11 | 46,344 |
| Huginn | 111,088 | 110,912 | 419,944 | 28 | 530,856 |

These are static specimen measurements, not live allocation maxima. The larger modules may include resources that are not comparable feature-for-feature.

## Proposed research architecture

```mermaid
flowchart TD
  N[Native Z6 II firmware] --> H[Candidate host and module ABI]
  H --> K[Shared hook ownership and diagnostics]
  K --> I[Input / property / menu services]
  K --> F[Frame / video services]
  I --> A[AF and camera controls]
  F --> V[Photo and video modules]
  V --> X[Independent HDMI research]
```

This is a design proposal. No implementation is selected or approved. Study native entry and return contracts, module identity, relocation bounds, allocation failures, initialization and rollback, instruction/data cache synchronization, task context, and non-interference with original operation. Keep provenance separate from technical selection and retain all stock protection functions.

See [resource conflicts](resource-conflicts.md) and [build planning](../BUILD.md).

## Refined architecture

AP-054-R3 proposes selective native Argus/xioi host and interface references, Z7 II registry/failure-handling and conditional shared SDKs. No entire external firmware or final host placement is selected. The Z7 II frame_producers interface provides a concrete architecture reference for common frame ownership, distinct standby/record continuations and preservation of unexpected handlers. Native compatibility, callback quiescence and rollback are separate validation gates. See [decision matrix](decision-matrix.md) and [extended audit](extended-conflict-audit.md).

## Recorded synthetic development decision

D01-R2 selects Argus as the primary native reference, xioi for card support and Z7 II for initialization/failure-handling architecture. Neither native placement is approved. The subsequent own synthetic ABI, integrated loader and transaction model are validated within their test harness, not against Nikon's native interfaces. A 32-byte synthetic structure is not interchangeable with any of the historical 12/16/20-byte API layouts. The common feature planning registry has been exercised; actual shared hook installation remains a subsequent step. See [development results](../validation/synthetic-development.md).

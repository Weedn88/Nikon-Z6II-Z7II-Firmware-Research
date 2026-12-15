# Dual EXPEED 6: comparative architecture

The master and slave firmware components were identified separately in both C1.70 packages. The study treats the two execution domains as distinct until interprocessor communication, address spaces and ownership contracts can be established.

```mermaid
flowchart TD
  F[Original C1.70 firmware package] --> M[Master component]
  F --> S[Slave component]
  F --> O[Other components]
  M --> B[Startup and memory initialization]
  M --> N[Native camera services]
  S -. candidate peer services .-> N
  N --> C[Controls and properties]
  N --> P[Photo and video pipeline]
  P --> H[HDMI output control]
```

This is a conceptual research model, not an established hardware block diagram. The dashed edge represents a research question rather than a verified interface.

## Observed relationships

The startup region contains shared patterns and native routine candidates in the two stock master images. AP-010 identified 12 unique common non-low-diversity aligned 4 KiB pages in the master comparison and one in the slave comparison; all were at matching offsets. Shifted or altered code would not necessarily be found by that method. AP-011 and AP-012 added bounded native function and scatter-initialization comparisons.

The Z7 II extension project provides source references for a slave loader, slave startup, peer ABI and AF inference integration. These are upstream architectural candidates. AP-025 inventoried AI-model and interprocessor references, including 85 Z7 II source candidates and six artifact candidates, and 15 source candidates and seven artifact candidates in the Z6 II AF Models project. Those counts describe discovery, not executed or benchmarked models.

## Outstanding questions

Determine processor responsibilities, interrupt/task ownership, shared memory and synchronization, DMA and cache coherency, and the effect of simultaneous AF, recording and storage workloads. Validate native calls on the correct processor; a matching master-side address cannot demonstrate that the slave is uninvolved. Establish measured resource budgets before choosing an extension architecture.

Related: [memory map](../memory-map/c170-eg.md), [AF research](../research/autofocus-controls.md), [validation](../validation/README.md).

## Emulator mapping evidence from the original AP-010 text report

The pinned qemu-expeed source refers to distinct master/slave image and RAM objects, 256 KiB SRAM regions for both processors, an additional 64 KiB master SRAM region and a dual-ring region. Its flash-image tool describes a 64 MB NOR model at 0x10000000 and payload base 0x10020000. The Z7 II QEMU project's independent board describes a 48 MiB ROM window at 0x10020000 and a paused-load check of 38,239,098 bytes and reset PC. The lab source includes an inferred RAM base of 0xb1800000 for its Z7 II profile, a 9 MiB code shadow and several separately modeled image/graphics workspaces; it also explicitly includes lab-only RAM. These are source/model properties and reported paused-load observations, not independently measured installed memory, native mapping or a full boot. The two emulator projects use different modeling assumptions. No physical RAM budget may be computed from their modeled allocations alone.

Evidence: AP-010 qemu_memory_references at the two [pinned revisions](../UPSTREAM.md); [text audit](../research/text-evidence-audit.md).

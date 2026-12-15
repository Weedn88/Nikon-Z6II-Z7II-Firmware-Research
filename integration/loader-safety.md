# Loader lifetime, ABI and placement comparison

AP-035 and AP-038-R1/R2. Source-derived findings refer to the pinned implementations, not to an independently reproduced camera boot.

| Property | Argus Z6 II | xioi Z6 II | Z7 II Extensions |
|---|---|---|---|
| ABI label | 1 | 1 | 1 |
| ARM32 API structure size | 16 bytes | 12 bytes | 20 bytes |
| Post-entry failure | Frees module storage | Frees module storage | Retains module storage |
| Architectural role in provisional plan | Native API reference | Native interfaces and card support | Registry, preflight and failure handling reference |

The important distinction is failure **after entry**. If an initialization routine registers callbacks, tasks or hooks before a later step fails, freeing its image could leave dangling references to executable code or data. The source review identified this potential use-after-free condition in the native Z6 II candidates, not an observed crash. Retaining the allocation, as the Z7 II loader does, reduces this particular lifetime risk but does not prove complete cleanup or rollback. The xioi multi-installation path raises a concrete partial-initialization concern. API size checks are not present in every Argus/xioi entry candidate, so a shared ABI version is insufficient to prove binary compatibility.

The two examined placement strategies differ: a stock zero-filled internal region intersects startup-copy sources, whereas another implementation extends the image. Neither was independently validated as safe. See [memory research](../memory-map/mmu-and-decompilation.md).

## Evidence recovered

AP-038-R1 reviewed 14 source files, 15 targeted safety sections, two placement candidates and two builder sources. AP-038-R2 recovered three historically referenced reports from the pinned Argus commit, all three verified against the pinned revision. The records report positive V3 and V4 module results and 10/10 host runs. The three reports reference the same host image. These are upstream historical tests, not independent replications or hardware recovery measurements. Nineteen module-entry candidates and twelve required loader checks were recorded.

## Proposed architecture and exclusions

One shared native Z6 II host, with source-derived native interfaces and carefully reviewed SDK contracts. No competing host instances or dynamic unloading are proposed. A transaction-like preflight and initialization contract must account for missing modules, invalid format/target, checksum and relocation errors, bounds, allocation/read failures, cache coherency, partial installation, callback lifetime and native fallback. These are validation requirements, not an implementation.

The provisional architecture does not select a final host placement or approve a loader. Recovery and rollback are unverified. No new native execution tests were run in either AP-038 follow-up.

Evidence: AP-038-R1/R2; numbered findings F-452–F-463. [Original loader comparison](README.md).

## D01 synthetic lifecycle and placement follow-up

D01-R2–R7 establish a tested synthetic lifecycle and ownership model with failure handling, conditional cleanup, resource quarantine and inhibited activation after uncertain rollback. No such result establishes native callback/task quiescence. D01-R4 reconfirms that the Argus 8192-byte zero window overlaps 8132 bytes of stock scatter copy sources, while the xioi append distance of 47176 bytes uses only a hypothetical linear boundary. Both placement candidates remain blocked; the primary Argus reference selection is not placement approval. See [synthetic validation](../validation/synthetic-development.md). Native boot, module ABI, rollback and physical recovery remain open.

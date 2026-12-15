# Finding index: F-331–F-469

Technical summaries of numbered research evidence, including later corrections and limitations. **Withheld** indicates administrative or environment-specific material excluded from publication. Upstream tests are not independent project replications. See [register overview](findings.md).

| ID | Public technical summary or disposition |
|---|---|
| F-331 | ACR N/CTS values reconstruct a maximum of 297 MHz in the inspected table; manual CTS use and physical PHY limit unproven. |
| F-332 | Two native capability queries read distinct fields and bits; their complete semantics are unresolved. |
| F-333 | DDC path identified; no confirmed SCDC transaction or HDMI 2.0 hardware capability. |
| F-334 | Catalogue remains 91 records: 23 research required, 57 source and 11 static evidence. |
| F-335 | Twelve control-flow regions, 62 direct call candidates, six capability literals and 90 references screened; positive PHY call controls passed. |
| F-336 | PHY helper writes six internal register-index candidates corresponding to DesignWare PLL, current, voltage, symmetry and termination controls; up to three configuration attempts. Exact silicon revision unverified. |
| F-337 | Public DesignWare-based Rockchip drivers contain 594 MHz profiles; these do not establish Nikon compatibility. |
| F-338 | No direct long-branch or aligned absolute pointer references to the scrambler routine found; other call mechanisms remain possible. |
| F-339 | All four apparent SCDC immediates were structure or stack offsets, not verified device-address references. |
| F-340 | A native capability setter and 18 direct getter-call candidates per camera found; the field is not established as an EDID capability bit. |
| F-341 | Catalogue evidence and priorities unchanged. |
| F-342 | Two PHY writers, two frame-composer callers and twelve table references identified; 36/36 paired PHY windows identical; no short scrambler-branch hits. |
| F-343 | Driver decision uses an input byte to select timing index and PHY class; UHD24/25/30 use class 1; VIC 96/97 default path later confirmed. |
| F-344 | First PHY profile bank demonstrably supplies ten bytes to native configuration. |
| F-345 | Second bank has eighteen ten-byte records; alternative color-depth role remains a hypothesis. |
| F-346 | Some PLL values match public DesignWare profiles; individual values are not unique to a clock group and cannot establish 594 MHz support. |
| F-347 | Three other PHY parameters come from the second argument; four configuration classes identified. |
| F-348 | Internal PHY I2C register-write routine established; it is not external SCDC negotiation. |
| F-349 | Catalogue evidence unchanged. |
| F-350 | 512 static mode decisions evaluated; all 256 paired input outcomes agree. |
| F-351 | VIC 93/94/95 select indices 15/14/13, class 1; VIC 96/97/98 select default index 0, class 3. No dedicated UHD50/60 branch in examined path. |
| F-352 | Upstream mode translation and configuration preparation identified; full structure semantics open. |
| F-353 | Upstream code assigns capability values 1, 2 or 3; EDID interpretation remains incomplete. |
| F-354 | VIC 63/64 select indices 16/17, class 1 (1080p120/100); both nominal 297 MHz. Physical output not measured. |
| F-355 | Only first PHY bank has verified direct references; second bank runtime use unconfirmed. |
| F-356 | Catalogue evidence unchanged. |
| F-357 | 292 lookup records, four upper control-flow regions, four prolog candidates, two builders and 28 field references screened. |
| F-358 | The original mode argument survives preparation and is used as the mode-to-VIC lookup index. |
| F-359 | Two next-level caller candidates identified per camera; origin of their arguments remains open. |
| F-360 | A native comparison with 30 was initially investigated as a possible frame-rate restriction; no such meaning established. |
| F-361 | Additional configuration fields store state and transfer arguments; full semantics not established. |
| F-362 | Paired preparation routines identified; capability logic remains open. |
| F-363 | Catalogue evidence unchanged. |
| F-364 | 512/512 isolated mode-selection tests pass, confirming the examined static decision matrix, not a complete camera boot. |
| F-365 | VIC 96/97 use the default index and PHY class in tested sections. |
| F-366 | The field compared with 30 is incremented and reset (62 access and 32 write candidates); operational counter interpretation better supported than a frame-rate limit. |
| F-367 | Both upper callers read three configuration fields to form their mode arguments. |
| F-368 | Two corresponding mode-storage write paths identified per camera; origin of input payload remains open. |
| F-369 | Group predicate accepts internal indices 66–69; this does not establish mode-setter acceptance. |
| F-370 | Two corresponding TBB tables with five and ten cases identified; resolution was initially incomplete. |
| F-371 | 202 field-access candidates and eight helper functions examined. |
| F-372 | Eight setter anchors, four setter routines, four TBB tables with 30 cases, twelve direct call and sixteen pointer candidates screened. |
| F-373 | Static whitelist contains 18 mode IDs: 2–5, 16–20, 31–34, 63–64 and 66–68. |
| F-374 | Internal 66/67/68 map to UHD30/25/24; 69 maps to DCI4K24 but is rejected. Zero entries 70/71 are not verified free IDs. |
| F-375 | Setter payload has a mode byte, companion byte, another configuration value and result field; complete semantics open. |
| F-376 | No direct setter caller identified; sixteen aligned function-pointer candidates support indirect dispatch. |
| F-377 | Local dispatcher control flow reconstructed (186 instruction candidates per camera); builder 97, two external targets each. Additional TBB initially unresolved. |
| F-378 | Catalogue evidence unchanged. |
| F-379 | 1,024/1,024 isolated setter-validation tests pass; all four sections accept the same 18 values and reject 238 each. |
| F-380 | Cumulative mode-selection and setter-validation tests: 1,536 passed; no full camera emulation. |
| F-381 | 218 paired table words, 169 equal raw values, eight matching known roles, eight pointer and ten PC-relative reference candidates. |
| F-382 | Indirect command table uses five groups, eight states and fourteen commands; 560 four-byte slots (2,240 bytes) per camera. |
| F-383 | Selected dispatcher and setter roles are state-dependent; the inferred table end also occurs in the HDMI configuration. |
| F-384 | 10/10 isolated TBB target tests pass. Tested cases select loop increment or status write, not a direct frame-rate choice. |
| F-385 | Catalogue evidence unchanged. |
| F-386 | Complete matrix contains 58 occupied and 502 zero slots per camera. |
| F-387 | 560/560 paired roles agree; all 58 occupied pairs have the same local relocation. Group occupancy: 7, 48, 1, 1, 1. |
| F-388 | 1,120/1,120 dispatch lookup tests pass; cumulative HDMI count then 2,666. Callback bodies not tested by lookup checks. |
| F-389 | Central command handler calls the decoder and obtains group and command indexes from output fields. |
| F-390 | Indirect callback pointer candidates found; direct callers and live registration unresolved. |
| F-391 | Initialization passes a constant to an indirect callback; event/message identity is a hypothesis. |
| F-392 | Catalogue evidence unchanged. |
| F-393 | Decoder windows match byte-for-byte over 200 bytes; 91 linear instruction candidates include embedded TBB data. |
| F-394 | Message layout contains callback candidate, message identifier, payload pointer and another callback argument. |
| F-395 | Fourteen message IDs statically mapped to command/group roles; two use payload groups and one has a conditional state path. |
| F-396 | Two decoded messages reach mode-setter roles in particular dispatch states; live message production not established. |
| F-397 | Paired registration call candidates and adjacent service labels identified; runtime registration unverified. |
| F-398 | 2,666 passing isolated HDMI cases recorded; no hardware or installation validation. |
| F-399 | Nineteen input identities and seven pinned upstream revisions verified in the consolidation audit. |
| F-400 | 2,666 archived results recounted, not rerun; 640/640 new decoder tests pass. Cumulative 3,306. |
| F-401 | Decoder matrix confirms the two state-dependent setter command roles; no complete camera execution. |
| F-402 | 91-record graph has no unknown dependency or cycle; no completed implementation, hardware or license validation. |
| F-403 | Twelve validation gates: two verified evidence checks, eight open and two not authorized. Full boot and recovery unresolved. |
| F-404 | HDMI and recovery conclusions consolidated; both high-frame-rate HDMI questions remain priorities. |
| F-405 | Withheld — administrative/environment-specific record. |
| F-406 | Twelve review domains yield 551 path-based candidates representing 496 distinct source files; not implementation approval. |
| F-407 | 21/21 targeted paths exist; all 91 features assigned provisional review strategies. |
| F-408 | Reference license documents identified for xioi, Z7 II, AF Models and emulators; no conventional root license found for Argus or Huginn. File-level assessment open. |
| F-409 | Ten AF Hold/Release requirements defined, including one-time state snapshot, restoration, profile change, failure and native AF-ON preservation; zero functional tests. |
| F-410 | Proposed architecture separates nine common foundations, six conditional SDKs and a mandatory thermal-safety requirement. |
| F-411 | Catalogue states unchanged; zero selected implementations. |
| F-412 | 14/14 planner regression tests and five profile checks pass; no build execution or schema error. |
| F-413 | Profile closure counts (current→proposed): Essential 25→24; Photo 64→64; Cinema 35→35; Complete 91→91; Custom 16→12. |
| F-414 | Example closure counts: AF Hold/Release 18→17; photo controls 22→21; AF models 20→17; basic video 18→14; HDMI N-Log HFR 18→15. Counts are not measured memory usage. |
| F-415 | Minimal AF configuration also resolves VIDEO_SDK; technical necessity remained open. |
| F-416 | Complete ARM32 compilation/linking and target binary-tool validation not established. |
| F-417 | Withheld — administrative/environment-specific record. |
| F-418 | Withheld — administrative/environment-specific record. |
| F-419 | 31/31 concrete source paths found, twelve host source comparisons, seven validation stages and 43 planned checks; no new native execution. |
| F-420 | Argus/xioi share loader lineage with Z7 II; ABI 1 alone does not establish binary compatibility. |
| F-421 | Z7 II AF shortcut does not fully implement temporary override/restore; Argus physical edge detection is a useful reference, not the desired complete contract. |
| F-422 | MIT notices appear in individual Argus files; absence of a central license is not evidence that every file is unlicensed. |
| F-423 | Recorded input integrity and evidence classifications unchanged; 3,306 HDMI tests remain the isolated baseline. |
| F-424 | Withheld — administrative/environment-specific record. |
| F-425 | Withheld — administrative/environment-specific record. |
| F-426 | 91 individual and 26 cross-cutting questions retained; 19 proposed packages; no automatic evidence-grade promotion. |
| F-427 | 480 historical evidence records indexed; all 91 feature entries have direct indexed references. Two features have unresolved references; semantic review incomplete. |
| F-428 | Four additional reference projects identified; see upstream attribution. |
| F-429 | Four previously unmapped Z7 II plugin candidates associated with AF confirmation, custom AF geometry, diagnostics and grid lines; semantic verification remains open. |
| F-430 | Thirteen historical conflict candidates retained; none resolved. |
| F-431 | Withheld — administrative/environment-specific record. |
| F-432 | Withheld — administrative/environment-specific record. |
| F-433 | 480/480 historical evidence hashes match the recorded baseline. |
| F-434 | Five unresolved references concern three distinct upstream host reports and two capture features; later recovery of reports in F-459. |
| F-435 | Aspeculum reference contains architecture documentation rather than implementation sources; not a runnable platform. |
| F-436 | External Ghidra export contains 440 indexed decompiled functions; address mapping initially unverified. |
| F-437 | Alternative container reference documents an X-H1 failure; correct checksums alone do not establish safe execution. Not a Nikon failure result. |
| F-438 | EXPEED QEMU reference has 139 blobs and two submodule entries (141 tree entries). |
| F-439 | Four additional references comprise 47 tree entries and 46 text files; broader source coverage is not semantic validation. |
| F-440 | Withheld — administrative/environment-specific record. |
| F-441 | Withheld — administrative/environment-specific record. |
| F-442 | External decompilation: 60,378 compressed bytes, 440,391 decompressed bytes, 17,446 text lines, 440 indexed entries. Function boundaries unvalidated. |
| F-443 | Index begins at zero; earlier token count included addresses embedded in function names. Runtime translation must be independently established. |
| F-444 | Initial direct comparison matches zero of eight known native anchors. |
| F-445 | 43 memory-reference files screened; two diagnostic implementations identified, not evidence of captured physical MMU state. |
| F-446 | Linear master sizes: Z6 II 38,750,136 B; Z7 II 38,239,096 B; Huginn 38,853,168 B. Huginn extends 55,856 B beyond assumed boundary, 11,544 nonzero. |
| F-447 | Five historical startup reports retained; no new native execution or hardware validation. |
| F-448 | Corrected index parser yields 440 unique entries and no parse errors; mapping remains unverified. |
| F-449 | 150 CP15 and 54 MMU/cache instruction candidates across overlapping ARM/Thumb interpretations; no physical memory map established. |
| F-450 | Two MMU diagnostic implementations identified; no verified binary dump available in the evidence. |
| F-451 | Withheld — administrative/environment-specific record. |
| F-452 | Three loader candidates, fourteen source files, fifteen safety-relevant paths and twelve loader validation requirements. |
| F-453 | Argus/xioi free module storage after failed entry; possible dangling callbacks, hooks or tasks create a lifetime risk. No observed crash. |
| F-454 | Z7 II retains failed-entry module storage to avoid dangling references; complete rollback still unproven. |
| F-455 | ABI 1 structure sizes are 16 B Argus, 12 B xioi and 20 B Z7 II; shared version does not prove compatibility. |
| F-456 | Zero-filled 8,192 B Argus candidate intersects two original scatter sources by 4 and 8,128 B; placement remains unverified. xioi instead extends the master image. |
| F-457 | Three previously missing upstream host reports located; report discovery is not independent test replication. |
| F-458 | Withheld — administrative/environment-specific record. |
| F-459 | All three recovered reports match pinned Argus evidence; historical host series 10/10 positive. No independent reproduction or physical recovery test. |
| F-460 | Nineteen entry candidates and twelve requirements; not all Argus/xioi entries check API size; Z7 II has broader hook preflight. |
| F-461 | Sequential installation in xioi allows failure after partial initialization; full rollback not demonstrated. |
| F-462 | Provisional architecture: one shared native host, target-specific interfaces, common preflight and error handling; no dynamic unloading. Placement and implementation not approved. |
| F-463 | Withheld — administrative/environment-specific record. |
| F-464 | Recovery survey: seven references, 109 documentation files, 80 candidate statements and ten requirements. Search hits are not recovery proof. |
| F-465 | Card removal and upstream safe-bypass are described as module-level fallbacks, not complete firmware recovery. |
| F-466 | Argus V3/V4 and 10/10 historical host results share the same referenced host image; physical recovery unvalidated. |
| F-467 | Historical Pre-Capture ring: 64 slots, 544 MiB configured budget; not measured physical consumption. |
| F-468 | Native fallback, full rollback, original-firmware reinstallation, boot and hardware recovery remain unverified; installation must not be approved. |
| F-469 | Withheld — administrative/environment-specific record. |

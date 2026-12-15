# MMU, startup and decompilation evidence

AP-037-R1/R2, AP-029 and AP-038-R1. Target Z6 II C1.70, comparison Z7 II C1.70. This is a static investigation, not a physical address-space specification.

## External Ghidra export

The pinned nikon-z6ii-firmware-tools reference contains a compressed decompilation and a separate function index. AP-037-R1 read 60,378 compressed bytes and 440,391 decompressed bytes (17,446 lines). The initial index scan recognized only one unique in-range address; AP-037-R2 corrected the parser, yielding 440 distinct records, zero parse errors and 440 names found in the C text. The index starts at zero; it cannot be used directly as a native address map.

| Address hypothesis | Ranges inside stock image | Exact known-anchor matches |
|---|---:|---:|
| Direct address | 0 | 0 |
| Image relative | 440 | 0 |
| Alternative ROM base | 398 | 0 |

Being within a mapped range is not evidence that a function matches its expected native counterpart. The eight checked native anchors were not established in the initial direct comparison. The external decompilation remains a useful reference, not a verified runtime mapping or a substitute for original-image validation.

## Startup and register candidates

The follow-up examined 262,144 startup bytes per image and 24 vector words across the reference study. It recorded 50 CP15 instruction candidates for each of the Z6 II, Z7 II and Huginn master images. Among the 54 MMU/cache-related candidates were:

| Candidate family | Count |
|---|---:|
| SCTLR | 24 |
| TTBR0 | 9 |
| DACR | 6 |
| Cache or barrier operations | 15 |

ARM/Thumb interpretations may overlap; these are not 54 independently established executed instructions. A register operand does not establish a page-table mapping. Two diagnostic dump candidates were identified, but no real binary MMU dump was verified.

## Placement implications

The original master images were inspected under a linear model. The Huginn image extends 55,856 bytes beyond the previously assumed boundary; 11,544 of these bytes are nonzero. This is a file-based interval observation, not a measured physical limit or a claim that the region is executable. A candidate 8,192-byte Argus host window was entirely zero in stock, yet intersects two startup source intervals by 4 and 8,128 bytes (8,132 total). The host changes startup initialization in its own design. Zero-filled stock data alone does not establish free placement.

The 64 MiB NOR model in QEMU is a model assumption, not physical flash capacity or partition validation. Full boot, runtime page tables, physical mapping, peak heap, DMA and cross-processor ownership all remain open.

Evidence: AP-037-R1/R2 and AP-038-R1; numbered findings F-442–F-450 and F-456. [Earlier memory observations](c170-eg.md).

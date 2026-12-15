# Comparative startup scatter records

AP-012 and AP-029, original C1.70 master images and the Huginn reference. The following table compares the recorded lengths in the order of the inspected startup table. The first four stock entries use the identified copy handler, the remaining twelve the zero handler. The table describes static initialization records, not measured physical memory.

| Record | Stock handler | Z6 II bytes | Z7 II bytes |
|---:|---|---:|---:|
| 0 | Copy | 716,216 | 716,216 |
| 1 | Copy | 4,188 | 4,188 |
| 2 | Copy | 288,900 | 289,748 |
| 3 | Copy | 509,048 | 29,048 |
| 4 | Zero | 32 | 32 |
| 5 | Zero | 65,536 | 65,536 |
| 6 | Zero | 3,407,872 | 3,407,872 |
| 7 | Zero | 36,780,160 | 68,624,640 |
| 8 | Zero | 137,085,952 | 184,361,984 |
| 9 | Zero | 33,833,984 | 48,109,568 |
| 10 | Zero | 835,809,280 | 1,236,029,440 |
| 11 | Zero | 8,538,624 | 5,692,416 |
| 12 | Zero | 19,499,664 | 19,593,040 |
| 13 | Zero | 30,719,048 | 30,674,760 |
| 14 | Zero | 50,712 | 50,712 |
| 15 | Zero | 14,286,848 | 14,286,848 |

Seven of the sixteen corresponding lengths match exactly. Equal lengths do not establish equal destinations or runtime ownership. Some virtual ranges may be backed by aliases or processor-specific mappings. Summing these records would not establish installed RAM or available heap.

## Huginn comparison

A direct comparison of source, destination, length and handler fields found two changed records relative to stock Z6 II. Record 3 uses the zero handler instead of the copy handler; the original 509,048-byte source was entirely zero. Record 12 starts eight bytes earlier and is eight bytes longer, keeping the exclusive end unchanged. The other fourteen records agree on these four fields. Some copied source contents differ despite equal table fields.

The corresponding stock Z7 II record 3 also points to an all-zero source, but its length is only 29,048 bytes. These observations explain why blank source ranges cannot be assumed to have identical allocation semantics across models. They do not establish the validity of any replacement host or the complete startup path.

The AP-038-R1 placement review found that 8,132 bytes of an inspected zero-filled 8,192-byte host candidate window intersect stock copy-source intervals. This is a static intersection, not proof of an observed overwrite. The examined Huginn image extends 55,856 bytes beyond the assumed linear image boundary; 11,544 are nonzero. Its physical address mapping and execution remain unverified.

## Evidence limit

The saved AP-029 scatter comparison has 16 records for each of the three images. The reported lengths and field differences above were recomputed from those records. The original component binaries were not re-executed, and no new camera measurements were made.

[Memory observations](c170-eg.md) · [MMU study](mmu-and-decompilation.md) · [Loader safety](../integration/loader-safety.md)

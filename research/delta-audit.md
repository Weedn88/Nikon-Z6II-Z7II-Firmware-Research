# Incremental evidence audit (AP-PUB-002)

This audit uses the actual structured research export and complete research journal, rather than conversation summaries. It extends AP-PUB-001 without rewriting its historical counts. The archive is private; raw source excerpts, operational records and individual environment information are not published.

## Inventory and transport integrity

| Item | Count |
|---|---:|
| ZIP entries | 112 |
| Manifest-listed files | 109 |
| File size and SHA-256 checks passed | 109/109 |
| Central research documents | 13 |
| Additional report files | 96 |
| JSON / Markdown / TSV among additional reports | 90 / 5 / 1 |
| New AP research report files | 75 |
| Development report files | 20 |
| Prior publication-export summary | 1 |

ZIP integrity passed. All 100 JSON entries in the archive parsed, including three export metadata files. Both TSV tables contain one header and 91 data rows with consistent column counts. All five additional Markdown report files were read. The 96 report files belong to the following families; repeated runs and copied report arrays are counted as files, not independent experiments.

| Package | Files |
|---|---:|
| AP-039-R1 | 6 |
| AP-049-R1 | 8 |
| AP-049-R2 | 7 |
| AP-049-R3 | 4 |
| AP-051-R2 | 6 |
| AP-053-R1 | 6 |
| AP-053-R2 (two runs) | 16 |
| AP-054-R1 | 11 |
| AP-054-R2 | 5 |
| AP-054-R3 | 6 |
| AP-PUB-001 (summary) | 1 |
| D01-R1 | 1 |
| D01-R2 | 1 |
| D01-R3-R1 | 3 |
| D01-R4 | 2 |
| D01-R5 | 4 |
| D01-R5-R1 | 5 |
| D01-R6 | 1 |
| D01-R7 | 1 |
| D02-R1 | 2 |
| Total | 96 |

The earlier D01-R3 attempt is recorded in the journal, not a separate structured report in this export.

The full report inventory lists 532 files: 405 JSON, 37 TSV, eight Markdown and 82 TXT. The 436 entries not included in AP-PUB-002 consist of 315 JSON, 36 TSV, three Markdown and 82 TXT. The first three counts agree with the 354 structured reports previously checked in AP-PUB-001. This is a count-level reconciliation, not a new identity check of every older report. The 82 older TXT reports were not included in either structured audit; they were subsequently supplied in [AP-PUB-003](text-evidence-audit.md), checked against this exact inventory and selectively reviewed. The full journal contains additional evidence but is not a substitute for all 82 files. An exhaustive semantic audit of all original research files is therefore not claimed.

## Numbered evidence correction

The complete journal contains 573 distinct numbered headings, F-001–F-573, each exactly once. In particular, F-162–F-168 are present in the original AP-020 evaluation, and F-282 records an administrative integrity checkpoint. The missing/empty classifications in AP-PUB-001 were limitations of its filtered export. See [recovered and subsequent findings](findings-470-573.md). The original 462-ID audit is retained as a historical result, not retroactively changed.

## Cross-record checks

- The final 91-record decision matrix and current catalogue have the same IDs, priorities (16/29/33/13) and dependencies. The 4,095 indexed unordered pairs are unique; no pair was approved for runtime compatibility in AP-054. The final matrix has 149 original reference groups, 148 with matches, plus seven additional exact references. The unresolved zebra wildcard is documented separately.
- All 40 stored AP-053 execution rows (8 + 16 + 16) explicitly pass, match expected values, preserve the stack and return to the harness. The two R2 result arrays are identical; all 11 corresponding artifact hashes match when run-specific names are removed. Repetition is not independent test design.
- All four report arrays carried from the first D01-R5 attempt to D01-R5-R1 are identical (24 policy records, six artifact-pair records, 42 linked-ABI records, 42 previous ABI records). Do not count these copies as new compiler runs.
- Twenty summary-designated reports record firmware built = false; 19 explicitly record flash authorized = false. Four report native module built = false, six native module ABI verified = false, three physical bandwidth verified = false, four native host placement verified = false, and two physical recovery verified = false. These are counts of recorded statements, not independent experiments; missing fields are not treated as false.
- D01-R1 records approval of the integration and HDMI planning documents and isolated development only. D02-R1 records a validated planning registry, not native activation or runtime compatibility.

The two corrected development interruptions, synthetic implementation results and test scope are separately described in [isolated development evidence](../validation/synthetic-development.md). No own combined Nikon firmware, native module, physical recovery or QEMU boot result is established by this export.

## Publication limits

Scientific observations, quantitative methods and public upstream identifiers may be summarized; no program text, binary artifacts, model weights, raw reports or private execution metadata are redistributed. Archive integrity is not independent reproduction of experiments. The older text-report availability gap was subsequently closed by AP-PUB-003. Further development/QEMU evidence, any additional semantic checks and the final privacy review remain outstanding.

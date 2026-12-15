# Evidence register and coverage boundary

The public chapters synthesize the available research records and AP-032/AP-034 results. Additional underlying research evidence is not distributed. The complete original evidence corpus was not examined during preparation of the initial snapshot. No new execution of camera firmware was performed for this document. AP identifiers below name the underlying research programme; the files themselves are not distributed.

| Work package | Recorded research scope | Public chapter |
|---|---|---|
| AP-001–AP-003 | Initial research assignment, repository setup and source baseline | Methodology / upstream |
| AP-004–AP-007 | Source comparison, loaders, ABI, native APIs, menu/control sources | Integration / AF controls |
| AP-008–AP-012 | Original firmware inventory, extraction, boot and memory, ARM/Thumb and scatter comparisons | Memory map / EXPEED 6 |
| AP-013 and R1/R2 | Isolated original routines and instrumentation differential | Validation |
| AP-014–AP-017 | Huginn provenance, binary differences, boundary research, modules and host comparison | Memory map / integration |
| AP-018–AP-020 | Video interface and encoder research | Video and communication |
| AP-021–AP-025 | Camera controls, menus, display, AF, models and dual EXPEED | AF controls / photo-display / EXPEED 6 |
| AP-026–AP-028 | Photo capture, video, playback and communication source survey | Photo-display / video and communication |
| AP-029–AP-031 | Memory and resource consolidation, toolchain and licensing audit | Memory map / validation / integration |
| AP-031-R1–R5 | HDMI source and native candidates, timing and register family | HDMI |
| AP-031-R6–R8 | Clock, scrambler, frame composer and PHY paths | HDMI |
| AP-031-R9–R12 | Mode matrix, upstream parameters, emulation and setter paths | HDMI |
| AP-031-R13–R15 | Setter validation, dispatch matrix and message decoder | HDMI / validation |
| AP-032 | Archived regression recount, new decoder tests, dependency and recovery audit | Validation |
| AP-033 | Implementation review planning and exact source inventory | Integration / AF controls |
| AP-034 | Offline configuration planner and profile validation | BUILD |
| AP-035 | Concrete source review and validation planning | Integration / AF controls / validation |

## Selected run identifiers

| Report family | Run |
|---|---|
| Original extraction | AP-009 |
| Huginn analysis | AP-015 |
| Memory and handler results | AP-029 |
| Resource consolidation | AP-030 |
| Toolchain/license audit | AP-031 |
| Mode emulation | AP-031-R11 |
| Setter acceptance/TBB | AP-031-R13 |
| Complete dispatch | AP-031-R14 |
| Message origin | AP-031-R15 |
| Consolidation and recovery audit | AP-032 |
| Implementation planning | AP-033 |
| Planner | AP-034 |
| Concrete source review | AP-035 |

The AP-033 record reports 496 distinct source-file candidates, 21/21 targeted paths present and 91/91 features assigned review strategies. AP-035 found all 31 requested source paths, 12 host source comparisons, four native AF input source files and seven license-document candidates. These are audit counts, not semantic or license approvals. Seven validation stages and 43 checks were planned, not executed.

## Publication boundary

Detailed per-address maps, raw messages, complete instruction listings, private scripts, source excerpts and extracted components are deliberately omitted. The public test results are descriptive summaries, not a complete reproduction kit. Full reconciliation against unexported evidence remains an outstanding research check. If a later revision has additional evidence, record the changed conclusion and its provenance in the changelog.

## Expanded snapshot v0.2.0

The scope described above applies to the initial snapshot. AP-PUB-001 subsequently supplied a private structured export. See [the expanded evidence audit](archive-audit-2026-12-14.md) for verified export counts, AP-036 through AP-052 follow-up coverage and remaining limitations. Unexported evidence has not been independently reconciled.

## Numbering and publication privacy

The export contains 463 candidate records, including one false-positive f2 heading. There are 462 distinct valid numbered IDs in F-001–F-469, including one export-empty record (F-282); F-162–F-168 were absent from that export. AP-PUB-002 recovers them directly from the complete journal, not by inference. Public documents exclude personal identifiers, machine configurations, private paths, internal timestamps, and operational details unrelated to the research results. Package identifiers identify research scope only.

See the [numbered finding register](findings.md) and [report-family coverage](report-coverage.md) for the expanded review.

## Subsequent evidence (v0.6.0)

| Package | Evidence reviewed | Limits |
|---|---|---|
| AP-051-R2 | Three shared symbol names, seven source records, three arbitration sources, three native menu sources, 11 shared menu literals, seven hypothetical dependency scenarios, 13 proposed integration contracts | No conflict resolved or dependency changed |
| AP-039-R1 | 20 source files in six targeted groups, eight stock native anchors, ten interface requirements | Zero complete native call contracts; no new native execution |
| AP-053-R1/R2 | Eight standalone then 16 standalone/linked synthetic cases; 14 readiness checks; successful repeat | No Nikon module or native ABI validation |
| AP-054-R1/R2 | 91 records, 117 questions, 4,095 possible pairs; 91 proposals with reference matches | Reference existence not semantic compatibility |
| AP-049-R1–R3 | Archive hash reconciliation, bounded constant search, emulator limitations, eight source reviews and seven targeted source reviews, eight planned stock measurements | No new native execution or physical measurement |
| AP-054-R3 | 91 proposals, 11 groups, 19 corrections, seven additional exact references, 23 conflict candidates, 11 HDMI stages | Zero semantic approvals |

The later evidence is based on the recorded research outputs available after AP-PUB-001; it is not an extension of the earlier 354-report raw-data audit by an independently verified report count. See [subsequent findings](subsequent-findings.md).

## Direct file-based follow-up (AP-PUB-002)

[Delta audit](delta-audit.md) reconciles 96 additional report files, 13 central documents and 573 numbered journal headings. The [recovered and later numbered entries](findings-470-573.md) preserve actual IDs. [Isolated development evidence](../validation/synthetic-development.md) separates synthetic ARM32 and model validation, recorded repeats, corrected failures and unvalidated native claims. The 82 older TXT reports were not included in either structured audit; [AP-PUB-003](text-evidence-audit.md) now records all 82 entries, their integrity and duplicate counts, and selected substantive checks against the domain chapters. This is not a new experiment.

## Z6 II runtime supplement (v0.9.0)

[Linux QEMU D11-R3E–R3L](z6ii-qemu-af-runtime.md) records new evidence from supplied runtime and static measurement summaries: debugger handover, stock native AF property calls, exact live/static area-table match, negative dispatcher/GPIO controls and eight Ex-MCU snapshots with unique AF-ON bit identification. The publication contains selected interface anchors consistent with the earlier native-anchor chapter, not a complete address map, raw logs or private scripts. This is separate from the historical AP report inventory and adds no independent cases to its earlier regression counts. No complete native AF acceptance case or own firmware boot is established.

## Development-era evidence reconciliation (v0.10.0)

The [D03–D10 research delta](development-research-delta.md) and [D02-R2–D11-R3D development report](../validation/z6ii-development-d02-d11.md) summarize additional private records. The three source export manifests (291 handoff, 112 D10-R8, 55 D11-R3C entries) were checked with zero mismatches; no independent execution or exhaustive semantic reread of all underlying reports is claimed. Historical AP counts remain unchanged. D10's 1,870 distinct revalidated test methods and D11's 56 new C methods are separately scoped, not native camera feature approvals.

## Read-only VM delta (v0.11.0)

The 2026-12-15 16:15 CET audit walked 28,709 files and found 17 checkpoint metadata records (002–018), 278 previously unseen filtered JSON records plus 32 structured log summaries, 29 source fingerprints and 46 additional archive records. Of 363 selected archive members, 348 matched a manifest and 15 lacked a corresponding manifest entry; zero mismatches or reported scan errors. The scan skipped 3,315 items under its filters/bounds and returned no active Git records; it is not an atomic snapshot or full archive verification. Previously unseen hashes need not be new research. Relevant findings are summarized in the [module continuation](../validation/z6ii-native-module-d11.md), [development history](../validation/z6ii-development-d02-d11.md) and [research delta](development-research-delta.md). No raw audit export, source, binaries or logs are distributed.

## Documentation re-evaluation (v0.11.1)

The 52 Markdown files in the pre-cleanup main tree were fetched. A structural scan of relative Markdown file-link targets found no missing targets; the four fenced examples were Mermaid diagrams, not program listings. This is a current-tree check, not a full Git history, external URL, anchor-rendering, copyright or licensing audit.

Three available private ZIP manifests were independently recalculated in this re-evaluation: 291/291 handoff, 112/112 D10-R8 and 55/55 D11-R3C entries, zero missing/mismatching/unlisted payloads (excluding each manifest itself). The D10 expected path/method identity set and passing results set each contain 1,870 distinct identities with zero set differences; all 72 recorded suites report equal executed/passed/identity counts. D11-R3C's two host result lists contain 30 port and 26 core passing case names. The R3L eight snapshots were recalculated: bit 21 of word 0 is the unique AF-ON pattern among the 160 sampled bits, with the Fn1 control distinct. R3G's natural setter return remains distinct from write/readback success. These checks are independent record reconciliation, not repeated firmware execution.

The later filtered VM export reports 348 selected manifest matches and 15 selected entries without a corresponding manifest, not an independently verified complete archive or raw trace. The 52 additional reported host methods remain separate from the 1,926 earlier accumulated identities. No new experiment, raw firmware, source code, disassembly or executable artifact was added. Current status is consolidated in [validation](../validation/README.md) and [roadmap](../ROADMAP.md); prior research and historical counts remain available in the linked chapters and version history.

## Reconstruction export (v0.12.0)

The private 16:42:03 CET reconstruction export was checked: 351/351 manifest entries match, one unlisted manifest file, no CRC errors. 899 indexed source records across four selected roots deduplicate to 268 specification records; 114 evidence-index records reference selected archive metadata. No reported extraction omissions. The latest staged root is R3V, not a promotion or atomic snapshot. The AST/lexical extracts are incomplete and project paths do not prove source rights. Selected, independently worded specifications are in [development](../development/README.md); the raw export remains private. No original tests or builds were rerun, no independent reimplementation or exact source restoration was demonstrated. R3V's reported prior native write confirmation is not an independently reviewed live trace.

## Independent reconstruction re-evaluation (v0.12.1)

The reconstruction archive was reopened: 351/351 manifest entries match, 1,013/1,013 module/evidence index references resolve, 114 evidence references deduplicate to 79 files, no duplicate root/path record, no CRC error. Common selected paths retain their hashes between the four exported inventories. Ten new compile-time assertions on an independently written synthetic ARM32 aggregate layout pass. The model contains only widths/counts/nesting; no original code was executed. R3O-FIX1's 14 A/B case identities match and the accepted QEMU summary's numeric getter/query fields were reconciled. The earlier raw trace remains unavailable, R3V write confirmation is still reported only, and the task probe has not been independently executed. See [reconstruction verification](../development/build-and-verification.md#independent-reconstruction-checks-v0121). These ten new documentation-validation assertions are kept separate from historical firmware test inventories.

# Nikon Z6 II & Z7 II Firmware Research

**Firmware reverse engineering and architecture research — C1.70**  
Research snapshot: 2026-12-15 · Documentation version: 0.12.1 (research publication candidate)

Independent comparative research into Nikon's Dual EXPEED 6 camera firmware, with the **Z6 II as the primary research and future development platform** and the Z7 II as a comparative and independently examined platform. This is a research publication, not an installable firmware distribution. It is not affiliated with Nikon or the referenced community projects.

This work follows the separate [Nikon Z8 Firmware Research](https://github.com/Weedn88/Nikon-Z8-Firmware-Research) project. Unlike the EXPEED 7 study, the present work concentrates on the two-processor EXPEED 6 generation, its native execution interfaces, and the limits of transferring community implementations between camera models.

[Consolidated findings and limitations](research/conclusions.md)

## Principal findings

- The two C1.70 master images share selected native routines and structural patterns, but differ in their memory layout and addresses. A blanket address translation is not justified.
- Native Z6 II loader implementations share substantial lineage with the Z7 II extension ecosystem; ABI version labels alone do not ensure compatibility.
- An offline study of the HDMI path reconstructed a state-dependent command dispatcher, mode validation, mode translation and timing/PHY configuration candidates. Isolated execution confirmed the tested decision paths, not a new HDMI output mode.
- 3,306 isolated HDMI test cases passed in the recorded baseline. A separate experiment showed a strong dependency of some startup routine emulation results on Unicorn instrumentation.
- An offline configuration planner resolved all five recorded profiles and passed 14 planning tests. It does not compile or authorize a firmware image.

## Documentation

| Area | Document |
|---|---|
| Research scope and methodology | [Research overview](research/README.md) · [Methods](research/methodology.md) |
| Comparative firmware architecture | [EXPEED 6](expeed6/README.md) · [Memory map](memory-map/c170-eg.md) |
| Community implementations | [Loader and ABI](integration/README.md) · [Upstream attribution](UPSTREAM.md) |
| Native camera functionality | [AF, controls and menus](research/autofocus-controls.md) · [Photo and display](research/photo-display.md) · [Video and communications](research/video-communication.md) |
| Independent HDMI investigation | [HDMI research](hdmi/README.md) |
| Offline validation | [Validation](validation/README.md) · [Recorded regressions](validation/2026-12-14-offline-results.md) · [Outcome reconciliation](validation/record-reconciliation.md) |
| Integration planning | [Build and resource planning](BUILD.md) · [Conflict matrix](integration/resource-conflicts.md) |
| Research limits and next steps | [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Evidence register](research/evidence-register.md) |
| Deutsch | [Deutsche Zusammenfassung](README.de.md) |

## Extended research

| Area | Document |
|---|---|
| Evidence coverage | [Archive audit](research/archive-audit-2026-12-14.md) |
| Additional technical findings | [Comparative findings](research/technical-findings.md) |
| Complete catalogue and open questions | [91 feature records](research/feature-catalogue.md) · [26 cross-cutting questions](research/cross-cutting-questions.md) |
| Memory and boot | [MMU and decompilation](memory-map/mmu-and-decompilation.md) |
| Loader safety | [Lifetime, ABI and placement](integration/loader-safety.md) |
| Integration | [Expanded conflict audit](integration/extended-conflict-audit.md) |
| Recovery | [Recovery evidence](validation/recovery-evidence.md) |

## Detailed evidence index

[Numbered findings](research/findings.md) · [Report-family coverage](research/report-coverage.md). All 573 numbered journal headings are now accounted for, including seven entries recovered from the complete journal. This does not imply a complete independent semantic review of every original report.

## Detailed comparative evidence

| Study | Document |
|---|---|
| Native encoder parameters | [Paired encoder-table comparison](research/encoder-comparison.md) |
| Camera controls | [Native AF windows and Hold/Release contract](research/af-control-contract.md) |
| Validation and recovery | [Gates and requirements](validation/gates-and-requirements.md) |
| Evidence consistency | [Cross-report consistency](research/summary-consistency.md) |
| Startup records | [Comparative scatter initialization](memory-map/startup-records.md) |
| HDMI clock and PHY | [Audio-clock reconstruction](hdmi/audio-clock.md) |
| Memory and buffers | [Static and configured resource budgets](integration/resource-budgets.md) |

## Current status — reconstruction export through D11-R3V

| Evidence level | Result |
|---|---|
| Historical AP research | 573 numbered journal headings accounted for; 532 report entries represented; 91 catalogue records, not completed features |
| Isolated host implementation | D10-R8: all 1,870 recorded test identities matched to passing results in 72 suites (939 historical, 931 new) |
| Isolated ARM32 AF port | D11-R3C: 56 distinct C case names, 86 Unicorn executions; accumulated earlier inventory 1,926, not a single joint run |
| Subsequent AF backend/module development | R3M/R3O-FIX1/R3Q: 52 further reported host methods, separately scoped; not merged into the reconciled inventory |
| Stock Z6 II guest | Original C1.70 UI reached; AF-ON/Fn1 status and selected property paths observed |
| Own RAM module in stock QEMU guest | Getter return reported with numeric read values [1,6,0,1] in the reconstruction summary; no atomic snapshot or independently inspected raw trace |
| Own native write/readback and restoration | R3Q probe prepared; subsequent R3V summary reports prior QEMU native write confirmed; full trace/readbacks not independently evaluated |
| Native task experiment | R3V staged T-Kernel probe; live execution, safe task context and revision ownership not established |
| Combined native firmware | No own modified image boot, complete native feature acceptance, physical recovery or flash approval established |

The original catalogue classifications (23 research-required, 57 source-evidence, 11 static-evidence) and the historical 23 conflict candidates describe earlier AP assessments. They are not current implementation or hardware-validation counts. The 19 unresolved D10-R8 conflict records have their own scope; see the development report. Original Nikon protections and separately verified exact-target recovery remain requirements for hardware deployment. QEMU-only development and physical installation are distinct.

## Reconstruction specification

[Development reconstruction guide](development/README.md) provides selected own interfaces, data structures, ownership and state contracts, AF module design, build parameters and behavioral acceptance requirements. The reconstruction export was checked (351/351 manifest entries). Exact source restoration and independent equivalent implementation remain unproved. No raw extracted code or firmware is distributed.

An independent synthetic ARM32 layout check passed ten compile-time assertions, including the module descriptor sizes and the 640-byte task report. See [reconstruction verification](development/build-and-verification.md#independent-reconstruction-checks-v0121). No original firmware or module was rebuilt.

## Development and evidence navigation

- [Historical research, coverage and recovered findings](research/delta-audit.md) · [AP-PUB-003 text audit](research/text-evidence-audit.md) · [Subsequent AP findings](research/subsequent-findings.md) · [Numbered findings](research/findings.md).
- [Provisional implementation matrix](integration/decision-matrix.md) · [HDMI development plan](hdmi/development-plan.md) · [Offline build research](BUILD.md).
- [D01–D02-R1 synthetic foundation](validation/synthetic-development.md) · [D02-R2–D11-R3D staged development](validation/z6ii-development-d02-d11.md) · [Additional research D03–D10](research/development-research-delta.md).
- [D11-R3E–R3L stock QEMU measurements](research/z6ii-qemu-af-runtime.md) · [D11-R3M–R3Q native module progression](validation/z6ii-native-module-d11.md).
- [Current validation boundaries](validation/README.md) · [Current roadmap](ROADMAP.md) · [Evidence register and re-evaluation](research/evidence-register.md) · [Historical versions](CHANGELOG.md).

## Distribution policy

Documentation and summarized findings only. No Nikon firmware, extracted images, modified firmware, binary modules, model weights, source code, patch files, full disassemblies or private logs are distributed. Obtain original firmware from Nikon. Firmware modification can cause data loss, storage corruption or permanent camera malfunction. Offline research is not an installation or safety guarantee.

No repository-wide documentation license has been selected. Third-party rights and attribution remain distinct from this documentation.

# Methodology and reproducibility

## Baselines

Use the exact original camera model and firmware version, record hashes for the input packages and extracted components, and preserve originals. The project repeatedly checked a manifest of 19 input files, comprising stock packages/components and Huginn references. Seven upstream Git revisions were pinned (see [UPSTREAM](../UPSTREAM.md)). The identity of the tracked reference revision was checked. Hash agreement establishes identity with the recorded baseline, not authenticity or authorization.

The relevant analysis libraries were Capstone (distribution 5.0.9) and Unicorn 2.1.4. Synthetic ARM32 object generation was tested. A complete target compiler/linker/binary-tool suite was not established. The presence of a tool is not equivalent to target validation.

## Static and comparative methods

- Separate firmware components and account for their trailing integrity data before comparing code extents.
- Compare aligned pages and bounded instruction windows; exclude low-diversity pages for exact-match discovery. A matching page can be data rather than code.
- Decode ARM and Thumb code in the appropriate state; use branch targets, prologues, literals and known positive controls to constrain interpretations.
- Treat a scan at every halfword as candidate discovery, not established instruction boundaries. Literal data and jump tables can be misidentified as instructions.
- Follow native references and control flow, recording unresolved indirect branches and external calls. Use model-specific anchors rather than assuming a constant global relocation.
- Compare pinned source implementations by file identity and normalized text, then separately examine semantics, ABI, resource ownership and provenance.

## Isolated execution

Selected unmodified code windows were mapped into Unicorn with explicitly initialized registers and synthetic memory. Tests stop at a specified boundary or return sentinel; code hooks may be used for bounded control-flow observations. Compare actual registers, outputs and memory to an independently derived expectation. Negative tests and unexpected behaviour are retained. The observed instrumentation dependence in startup handlers motivates avoiding memory-write hooks in subsequent decision tests and verifying memory before and after execution.

The test harness does not model a complete camera, real peripherals or physical electrical behaviour. It cannot establish capture throughput, thermal stability, updater acceptance or recovery.

## Evidence vocabulary

| Label | Meaning |
|---|---|
| External source | Documented or implemented by a referenced project; attribution required |
| Static observation | Direct observation from local binary/source analysis |
| Interpretation | Inferred semantics; competing explanations remain possible |
| Isolated execution | Specified cases executed in a controlled emulator |
| External hardware claim | Report from another developer, not reproduced here |
| Own physical validation | Hardware test by this project; none recorded for the combined Z6 II development |
| Open | Insufficient evidence to conclude |

The public report contains original prose and aggregated results rather than source or raw instructions. It is traceable to named private report records, but public readers cannot rerun all tests from this repository alone. This is a deliberate distribution limitation, not a claim of fully open computational reproducibility.

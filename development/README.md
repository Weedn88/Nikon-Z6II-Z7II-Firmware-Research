# Z6 II C1.70 reconstruction specification

Scope: own development design and observed interfaces, extracted from the private reconstruction export dated 2026-12-15 16:42 CET. This is a specification for independent reimplementation, not a source distribution or an installable firmware.

## Reading order

1. [Architecture and interface contracts](architecture-and-interfaces.md): own SDK layers, signatures, state and ownership.
2. [Native AF module specification](native-af-module.md): target-specific mapping, project-defined module interface and experimental task progression.
3. [Build and verification specification](build-and-verification.md): toolchain, acceptance cases and unresolved prerequisites.
4. [Existing implementation history](../validation/z6ii-development-d02-d11.md) and [runtime evidence](../research/z6ii-qemu-af-runtime.md) provide the research context.

The export contains 899 source-version index records across the active tree and D10-R8, D11-R3Q and D11-R3V staged trees, with 268 distinct specification records and 114 evidence-index records. All 351 exported manifest entries were independently checked; the manifest itself is the only unlisted member. No CRC error was found. The latest candidate is not an approved promotion. The extraction is not an atomic snapshot, and neither its Python AST summaries nor lexical C declarations are complete specifications of the original implementation. The source path classification does not establish reuse rights.

Only selected design facts are reproduced here in independently worded form. Full extracted specifications, function bodies, Nikon code, binaries, model weights, raw logs and private paths are not distributed. Exact restoration still requires the private project sources/checkpoints; a clean reimplementation from these documents has not been demonstrated.

## Integration order

Start with the synthetic host contracts, a shared hook/property/input owner and the settings/feature registry. Add leased memory/frame/timebase services and protection arbitration before feature clients. Preserve the existing AF state machine and validate the native adapter separately in QEMU. Do not equate modeled atomicity with stock task exclusion; require readback and native ownership evidence before deploying persistent overrides. The prepared R3V experiment is not an established native task contract. After validated RAM-only operation, a modified-image experiment requires its own placement, ABI and startup evidence. Hardware flash requires separate authorization and verified exact-target recovery.

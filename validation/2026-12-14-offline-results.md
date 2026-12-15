# Offline results — 2026-12-14

## Startup handler instrumentation experiment

AP-030 (AP-013-R2 hook isolation) compared two memory configurations and four instrumentation settings, with 32 tests in each cell. The recorded results aggregate as follows:

| Instrumentation | Passed | Total |
|---|---:|---:|
| No hooks | 64 | 64 |
| Code hook only | 64 | 64 |
| Memory hook only | 24 | 64 |
| Both hooks | 24 | 64 |

The instrumentation dependence was reproducible in these cases. No causal mechanism in Unicorn was conclusively established. It would be inappropriate either to discard the negative results or to infer that stock camera code fails in real use. Subsequent isolated tests avoided memory-write instrumentation. The original startup audit and the follow-up are preserved internally.

## HDMI baseline

The four archived per-case results below were counted and hashed in AP-032. They were not rerun by that audit. The additional decoder test was newly executed in AP-032.

| Research package / experiment | Tests passed | SHA-256 recorded by AP-032 |
|---|---:|---|
| AP-031-R11 / driver-mode selection | 512 | `7f78dbd3fb2897f70c7fdc6790900780d16691056518a23f0d07fc7c90b58dd0` |
| AP-031-R13 / setter acceptance | 1,024 | `e48ad5d062181c6c57656b820c5145a8996a53fd861d9e5759d2320532584c48` |
| AP-031-R13 / TBB target selection | 10 | `a7b9dcc25b44e52c3a20a46f76dc69d884008a62d9539c66908e54126ecf8d35` |
| AP-031-R14 / dispatch lookup | 1,120 | `8cb1cf8092ba9db31b16a627fefd972bc31983c5a56c4096888fd6a846aa830c` |
| AP-032 / message decoder | 640 | Not recorded in supplied summary |

Total 3,306 passing isolated HDMI cases. The hashes identify private evidence files and are not download links. They were recorded in AP-032, not independently calculated against the underlying report files for this public snapshot.

## Planner regression

AP-034 passed all 14 recorded tests: transitive closure, shared dependency uniqueness, topological order, deterministic order, unknown feature rejection, unknown dependency rejection, cycle rejection, self-cycle rejection, empty selection, current foundation inclusion, proposed safety preservation, AF selection preservation, HDMI selection preservation and no automatic authorization. Five profile counts matched the existing catalogue. See [BUILD](../BUILD.md).

## Negative and unresolved results

No complete native boot. No physical HDMI measurement. No proof of runtime mapping for the additional Huginn image region. No integrated AF Hold/Release test. No complete toolchain validation. No verified physical recovery procedure. These are open research conditions, not claimed failures of the camera itself.

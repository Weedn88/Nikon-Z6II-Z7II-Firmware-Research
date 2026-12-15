# Independent reconciliation of recorded test outcomes

This review examines the saved structured results. It does not execute camera firmware again. The comparison of expected and actual fields checks consistency of the recorded observations, not the independent correctness of the original expectation model.

| Test family | Distinct recorded cases | Reported passes | Direct expected/actual agreement |
|---|---:|---:|---:|
| AP-031-R11 — mode selection | 512 | 512 | 512 |
| AP-031-R13 — setter acceptance | 1,024 | 1,024 | 1,024 |
| AP-031-R13 — TBB target selection | 10 | 10 | No separately comparable fields |
| AP-031-R14 — dispatch lookup | 1,120 | 1,120 | 1,120 |
| AP-032 — decoder | 640 | 640 | 640 |
| Total | 3,306 | 3,306 | 3,296 |

The ten TBB records identify tested targets and report success, but do not expose separate expected and actual outcome fields in the supplied export. They retain the original limited evidence classification. No test cases were added by this review.

## Native mode decisions

Both cameras have identical recorded outcomes for all the following examined inputs.

| CTA VIC | Timing index | PHY class |
|---:|---:|---:|
| 63 | 16 | 1 |
| 64 | 17 | 1 |
| 93 | 15 | 1 |
| 94 | 14 | 1 |
| 95 | 13 | 1 |
| 96 | 0 | 3 |
| 97 | 0 | 3 |
| 98 | 0 | 3 |

All four setter sections cover 256 distinct byte inputs. Each accepts the same 18 identifiers (2–5, 16–20, 31–34, 63–64 and 66–68) and rejects the remaining 238. This is evidence for the tested acceptance logic, not for successful capture in accepted modes.

The 1,120 recorded actual dispatch pointers agree with the separate 1,120-slot static matrix. Each camera contains 58 occupied and 502 empty slots; the occupied groups contain 7, 48, 1, 1 and 1 entries respectively. The matched pointer lookup is not execution of the pointed-to callbacks.

## Feature graph and planning

A separate traversal of the 91-feature dependency graph found no unknown dependency and no directed cycle. All 91 records retain their original evidence classifications (23 research required, 57 source evidence, 11 static evidence). No completed test-build, hardware or license validation flag was present. The 14 distinct planner results report success; five profile records confirm the recorded baseline.

These are checks of evidence consistency and graph structure. They do not establish native boot, combined module compatibility, measured resource budgets, physical HDMI output or safe firmware recovery.

[HDMI research](../hdmi/README.md) · [Earlier validation](2026-12-14-offline-results.md) · [Feature catalogue](../research/feature-catalogue.md)

## Later archive and synthetic-tool reconciliation

AP-054-R2 and AP-049-R1 verified the four historical HDMI reports against their recorded SHA-256 identities (2,666 cases). AP-049-R1 also checked the 640 decoder records, all explicit pass fields and the recorded decoder SHA-256 (e14d307b0168b7f55d1d94e76e641d405c575c3a1bf1c48c2faa76d08f300d75). No additional native HDMI cases were executed; the ten TBB cases retain their pass-only scope. AP-053-R2 is separate synthetic toolchain evidence: 16/16 cases and 14/14 readiness checks, reproduced in a repeat run. See [build planning](../BUILD.md).

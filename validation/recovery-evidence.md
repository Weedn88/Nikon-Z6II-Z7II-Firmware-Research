# Recovery evidence and validation boundary

AP-052-R1 examined seven reference projects, 109 documentation files and 80 candidate recovery statements. Three historical host reports were reviewed and ten recovery requirements recorded. Keyword matches are not verified recovery mechanisms.

| Mechanism | Evidence | What it does not demonstrate |
|---|---|---|
| Removal of extension storage | Described by xioi as a module-level fallback | Recovery from a damaged host or firmware image |
| Huginn safe-bypass mechanism | Described by the upstream project | Restoration of the original firmware or recovery before host execution |
| Argus historical host tests | Positive V3/V4 results and 10/10 host runs, same referenced host image | Independent physical recovery or reinstall tests |

The following remain unverified in this project: native fallback without a module; full rollback after partial installation; original firmware reinstallation; recovery from boot failure; and hardware-level recovery. No new execution tests were recorded in AP-052-R1.

A failed extension load, a failure after callbacks have been installed, an interrupted firmware update, and a failure before any host runs are distinct fault classes. No module-level fallback is sufficient evidence for all four. An offline package or emulation pass is not updater acceptance, hardware boot or recovery certification.

Verified recovery for the exact target revision remains an explicit flash blocker. The native thermal, storage and battery protection paths must be preserved. No installation instructions or firmware binaries are distributed.

Evidence: AP-052-R1; numbered findings F-464–F-469. See [loader safety](../integration/loader-safety.md).

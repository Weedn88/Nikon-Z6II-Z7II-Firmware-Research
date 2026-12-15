# Static and configured resource budgets

AP-029 consolidated reference module sizes and configured memory limits. The values below are categorized by measurement scope; none is a measured peak live allocation.

| Evidence | Bytes | Classification |
|---|---:|---|
| Argus module | 980,520 | Static image plus BSS |
| xioi module | 46,344 | Static image plus BSS |
| Huginn embedded module | 530,856 | Static image plus BSS |
| Argus RAW ring | 402,653,184 (384 MiB) | Configured limit |
| Argus JPEG ring | 167,772,160 (160 MiB) | Configured limit |
| Z7 II Pre-Capture ring | 134,217,728 (128 MiB) | Configured limit |
| Z7 II FTP optional send buffer | 4,194,304 (4 MiB) | Configured optional buffer |
| Z7 II gallery optional send buffer | 4,194,304 (4 MiB) | Configured optional buffer |

The two Argus limits sum arithmetically to 544 MiB; this is not evidence that both are fully allocated simultaneously. The reference implementations have different feature coverage and memory-accounting scopes. The sum of configured limits, image sizes and startup records would not establish a safe combined resource budget.

## Five feature-specific resource reviews

AP-051-R1 preserves five specific requirements: historical configured Pre-Capture ring usage (64 slots, 544 MiB); RAW buffer lifetime, storage and heap overlap; model weights, inference workspace and frame buffers; encoder/capture buffers, DMA and sustained storage; HDMI pipeline throughput and frame-buffer ownership. None has a measured physical memory budget in this research. The complete historical conflict matrix remains unresolved for Z6 II.

The dependency graph provides a distinct result: of the fourteen tested AF and infrastructure roots, only THERMAL has a dependency path to VIDEO_SDK, and that path is direct. This is a recorded graph edge, not proof that video services are necessary for the AF feature or that they can safely be removed. Thermal protection remains mandatory.

[Conflict audit](extended-conflict-audit.md) · [Build planning](../BUILD.md)

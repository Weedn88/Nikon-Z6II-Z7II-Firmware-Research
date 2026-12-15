# HDMI mode control and high-frame-rate feasibility

**Independent comparative study, AP-031-R1 through R15 and AP-032.** Target: Z6 II C1.70, with Z7 II C1.70 as a matched comparison. The proposed outcome is genuine UHD50p 10-bit N-Log 4:2:2 output; UHD60p/59.94p is secondary. Neither is implemented or physically validated.

## 1. Research approach

Follow the native path in both cameras from configuration and mode validation to timing selection, register programming and the upstream producer. Compare homologous tables and functions, distinguish candidate offsets from confirmed instruction boundaries, and use isolated execution to verify narrow decision logic. Register references were compared with the public Synopsys DesignWare HDMI driver architecture. This supports a controller-family interpretation, not an identified silicon revision.

## 2. Reconstructed logical path

```mermaid
flowchart TD
  A[Video mode / camera menu: producer unresolved] --> B[Native message decoder]
  B --> C[State-dependent command dispatch]
  C --> D[Mode setter and validation]
  D --> E[Internal mode storage]
  E --> F[Mode-to-VIC translation]
  F --> G[Timing and PHY profile selection]
  G --> H[Frame composer and transmitter configuration]
  H -. unverified negotiation and link behaviour .-> I[Physical HDMI output]
```

The figure is a synthesis of bounded native analyses, not a trace of a complete camera execution. In AP-031-R13 the four tested setter validation sections accepted the same 18 values over the tested byte domain. The test stops at accept/reject boundaries and does not execute the accepted mode. The UHD internal identifiers 66, 67 and 68 map to CTA VIC 95, 94 and 93 respectively. Index 69 maps to VIC 98 (DCI 4K24) but is rejected by the examined setters. Adjacent zero entries do not establish that those identifiers are free for use.

| CTA VIC input | Nominal format | Observed selection behaviour in tested driver |
|---|---|---|
| 63 | 1080p120 | Distinct existing timing selection |
| 64 | 1080p100 | Distinct existing timing selection |
| 93 | UHD24p | Distinct existing timing selection |
| 94 | UHD25p | Distinct existing timing selection |
| 95 | UHD30p | Distinct existing timing selection |
| 96 | UHD50p | Default selection, not a dedicated UHD50 profile |
| 97 | UHD60p | Default selection, not a dedicated UHD60 profile |

All 256 byte inputs per camera were compared in the isolated mode-selection experiment (512 cases). This establishes behaviour of the examined decision section, not all possible paths in the firmware. A numeric comparison with 30 in an upstream structure was initially investigated as a possible frame-rate limit. Later increment and reset patterns strongly suggest an operational counter instead. It is not a verified frame-rate field and should not be treated as one.

## 3. Command dispatch and message translation

The reconstructed dispatch matrix has five groups, eight states and fourteen command slots (working semantic labels), or 560 pointer slots per camera. Of these, 58 were occupied and 502 were zero. All 560 paired slot roles agreed; each occupied pointer pair had the same local relocation offset. The native index calculation and pointer lookup agreed with the independently enumerated table in 1,120 isolated cases. The underlying callback targets were not executed by those tests.

| Dispatch group | Occupied slots | Total slots |
|---|---:|---:|
| 0 | 7 | 112 |
| 1 | 48 | 112 |
| 2 | 1 | 112 |
| 3 | 1 | 112 |
| 4 | 1 | 112 |

Two commands lead to mode setters in specific states. AP-031-R15 identified the native message decoder and registration candidates; AP-032 tested 32 message values, five payload-group inputs and two synthetic states per camera (640 total). All expected output/return checks passed. This does not establish the producer in the actual camera menu, live registration, or complete runtime reachability. No real messages were injected into a physical device.

## 4. Timing and link constraints

The study identified matching 56-byte timing table layouts and geometry consistent with established UHD24/25/30 timing. It also identified native frame-composer register programming and 10-byte PHY-profile candidates. The audio clock-recovery constants correspond to a set of inferred TMDS rates topping out at 297 MHz in the inspected table. This is a bound on the observed records, not a physical transmitter maximum. An additional profile bank was identified but its runtime use is unresolved.

The DesignWare-like register layout, PHY internal writes and scrambler-control routine are important independent findings. Candidate DDC/EDID and SCDC references still require semantic and runtime verification; some earlier SCDC-like immediate values were subsequently recognized as unrelated structure/stack offsets. The actual scrambling negotiation was not observed.

For standard UHD50/60 4:2:2 timings, a nominal 594 MHz TMDS character clock corresponds to 17.82 Gbit/s aggregate serial signalling (594 MHz × 10 bits × 3 lanes), compared with 8.91 Gbit/s at 297 MHz. These are theoretical link calculations, not measured camera bandwidth. A move from 60 to 50 frames/s may reduce processing load but does not reduce the standard nominal TMDS character clock for those formats. The exact controller, PHY, board and sink capabilities are unknown.

## 5. Interpretation and limits

The observations show at least two distinct software constraints in the examined path: mode acceptance and dedicated driver mode selection. They do not establish why Nikon selected these modes, nor whether the physical hardware can operate at 594 MHz. A menu-only change would not resolve the missing dedicated selection in this path. It would also not establish the availability of a high-frame-rate 10-bit N-Log image stream. External signalling could repeat frames or carry a lower-precision image in a nominal 10-bit representation.

Future work must establish native message production, complete mode routing, EDID/SCDC negotiation, scrambling, clock and physical link capability, image pipeline depth and distinct frame cadence. It must also examine processing, DMA, storage and thermal effects. No third-party PHY electrical values were applied, no clocks were changed, and no camera registers were accessed in these tests.

## 6. Recorded test families

| Experiment | Passed / total |
|---|---:|
| Isolated driver-mode selection | 512 / 512 |
| Setter acceptance | 1,024 / 1,024 |
| Additional TBB target selection | 10 / 10 |
| Dispatch lookup | 1,120 / 1,120 |
| Message decoder | 640 / 640 |
| Total | **3,306 / 3,306** |

AP-032 re-counted the archived first four families (2,666) rather than re-running them, and executed the 640 new decoder cases. The public documentation does not include executable harnesses. See [validation](../validation/2026-12-14-offline-results.md) for report IDs and checksums.

The [ACR and clock study](audio-clock.md) provides the eight paired N/CTS values and separates inferred clocks from theoretical UHD link requirements.

## 7. Later feasibility research (AP-049-R1–R3)

The four archived regression families were hash-verified again; all 640 decoder records explicitly report pass and the decoder report checksum matched the recorded reference. The total remains 3,306 historical cases, not additional executions. A bounded Thumb MOVW/MOVT search for message constants 0x42061000–0x4206101f (up to 64 bytes between the instructions, with conservative linear filtering) found zero upper-half candidates in the two master payloads (38,750,136 and 38,239,096 bytes). The synthetic signature control passed. This negative result applies only to the searched construction form; the actual producer remains unresolved.

The examined qemu-expeed HDMI source models hotplug and limited register behaviour, not a complete transmitter, PHY or high-rate image path. The native RAW geometry code and Z7 II shared frame-dispatcher architecture supply useful references, but do not prove a processed HFR N-Log stream. See [video research](../research/video-communication.md).

The revised [HDMI development plan](development-plan.md) prioritizes the existing DX UHD50p sensor mode as a provisional starting point and tests physical capability early. Eight stock-camera reference cases are planned; none has been measured. The original 10-bit 4:2:2 N-Log requirement remains unchanged.

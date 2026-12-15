# HDMI audio-clock reconstruction and PHY evidence

AP-031-R5 through AP-031-R9. The original interpretation of the small clock-like table was refined by identifying audio clock-recovery (ACR) parameters. The two camera tables have eight corresponding N/CTS pairs, all identical. At an assumed 48 kHz audio sample rate, the standard relationship gives the inferred TMDS character clock:

`TMDS clock = 128 × audio sample rate × CTS / N`

| Index | N | CTS | Inferred MHz |
|---:|---:|---:|---:|
| 0 | 6,144 | 27,000 | 27.000 |
| 1 | 6,144 | 27,027 | 27.027 |
| 2 | 11,648 | 140,625 | 74.176 |
| 3 | 6,144 | 74,250 | 74.250 |
| 4 | 5,824 | 140,625 | 148.352 |
| 5 | 6,144 | 148,500 | 148.500 |
| 6 | 5,824 | 281,250 | 296.703 |
| 7 | 5,120 | 247,500 | 297.000 |

All sixteen saved values were recalculated from N, CTS and the assumed sample rate, agreeing with the recorded values. This arithmetic does not measure a hardware clock or establish whether a particular CTS field is selected during live operation.

## Relation to the proposed high-frame-rate output

| Nominal UHD timing | Horizontal total | Vertical total | Pixel clock | Nominal aggregate TMDS signalling for 4:2:2 |
|---|---:|---:|---:|---:|
| 25p | 5,280 | 2,250 | 297 MHz | 8.91 Gbit/s |
| 30p | 4,400 | 2,250 | 297 MHz | 8.91 Gbit/s |
| 50p | 5,280 | 2,250 | 594 MHz | 17.82 Gbit/s |
| 60p | 4,400 | 2,250 | 594 MHz | 17.82 Gbit/s |

The first two nominal timings are consistent with the inspected UHD mode records. The last two are theoretical standard timings, not modes confirmed on either camera. A lower frame rate of 50 rather than 60 does not reduce the nominal 594 MHz clock for these timings; it could reduce the required number of frames processed per second.

The static controller-family interpretation is supported by register organization, frame-composer geometry programming and the distinction between internal PHY I2C and external DDC. It remains inappropriate to import electrical settings from another SoC on this basis. A separate PHY profile bank is present but its runtime use and clock association are unverified. Four apparent SCDC immediates were reclassified as ordinary offsets in AP-031-R7. No actual scrambling negotiation was established.

The limiting question is therefore not simply a software frame-rate number. The native producer, mode acceptance, timing selection, PHY and negotiation, image precision, unique frame cadence, throughput and thermal constraints are separate unresolved conditions. The maximum inferred ACR clock in the observed records is not a physical transmitter limit.

[HDMI research](README.md) · [Recorded outcome reconciliation](../validation/record-reconciliation.md)

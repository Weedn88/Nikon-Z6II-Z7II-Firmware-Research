# Nikon Z6 II & Z7 II – Firmwareforschung

Unabhängige vergleichende Untersuchung der Firmware C1.70 und der Dual-EXPEED-6-Architektur. Primäre Entwicklungsplattform ist die Nikon Z6 II; die Z7 II dient als Vergleichsplattform. Ergänzung zur [Z8-Forschung](https://github.com/Weedn88/Nikon-Z8-Firmware-Research). Dokumentationsstand 0.12.1; letzter ausgewerteter Rekonstruktions-Export: 15.12.2026, 16:42:03 MEZ.

## Aktueller Stand

| Bereich | Nachweis |
|---|---|
| Historische Forschung | 573 Befundüberschriften, 532 Berichtseinträge, 91 Funktions- und Infrastrukturdatensätze; keine 91 fertiggestellten Funktionen |
| HDMI | 3.306 historische isolierte Testfälle; keine physische UHD50p-N-Log-Ausgabe nachgewiesen |
| D10-R8 | 1.870/1.870 dokumentierte Testidentitäten mit passenden bestandenen Ergebnissen in 72 Suiten |
| D11-R3C | 56 unterschiedliche C-Testfälle und 86 Unicorn-Ausführungen; 1.926 kumulierte frühere Testidentitäten, kein gemeinsamer Durchlauf |
| D11-R3M/R3O-FIX1/R3Q | 52 weitere gemeldete Host-Testmethoden, getrennt geführt bis zum vollständigen Identitätsabgleich |
| Originalfirmware in QEMU | Kameramenü erreichbar; AF-ON/Fn1-Statusbits und ausgewählte native AF-Property-Zugriffe beobachtet |
| Eigenes RAM-Modul | Aufruf und Rückkehr aus dem Nikon-Getter laut manifestabgeglichenem VM-Zusammenfassungsdatensatz; vollständiger Trace nicht unabhängig geprüft |
| Nativer Schreib-/Rücklesetest | R3V meldet früheren QEMU-Schreibtest bestätigt; vollständiger Trace und Rücklesewerte nicht unabhängig geprüft |
| Nativer Task | R3V vorbereitet; Live-Ausführung, sicherer Taskkontext und Revisionseigentum nicht nachgewiesen |
| Eigene kombinierte Firmware | Kein bestätigter Boot einer modifizierten Firmware, keine vollständige native Funktionsabnahme, keine physische Recovery oder Flashfreigabe |

## Rekonstruktion

[Technische Rekonstruktionsspezifikation](development/README.md): eigene Modulstruktur, Schnittstellen, Datenstrukturen, Zustandsverträge, Buildparameter und ausgewählte Testanforderungen. Alle 351 manifestierten Exportdateien stimmen. Keine vollständigen Quellen oder Nikon-Code enthalten. Eine unabhängige gleichwertige Neuimplementierung wurde noch nicht getestet.

Die erneute Validierung bestätigt alle 1.013 Indexverweise und zehn unabhängige synthetische ARM32-Strukturprüfungen. Der rekonstruierte Modulzustand umfasst 224 Byte, die Aufrufstruktur 44 Byte, die Ergebnisstruktur 32 Byte und der Task-Bericht 640 Byte. Die akzeptierte QEMU-Zusammenfassung enthält die Getter-Werte [1,6,0,1]; sie kennzeichnet den Snapshot ausdrücklich als nicht atomar. Kein neuer nativer Lauf, keine vollständige ABI-Freigabe. [Prüfnachweis](development/build-and-verification.md#independent-reconstruction-checks-v0121).

## Technische Dokumentation

- [Forschungsübersicht](research/README.md), [Befundregister](research/findings.md), [Evidenzaudit](research/evidence-register.md) und [Implementierungsmatrix](integration/decision-matrix.md).
- [Synthetische Entwicklungsgrundlage D01/D02-R1](validation/synthetic-development.md), [Entwicklungsstand D02–D11](validation/z6ii-development-d02-d11.md) und [zusätzliche Forschung D03–D10](research/development-research-delta.md).
- [QEMU-Reverse-Engineering D11-R3E–R3L](research/z6ii-qemu-af-runtime.md) und [nativer Modulfortschritt D11-R3M–R3Q](validation/z6ii-native-module-d11.md).
- [Validierungsstatus](validation/README.md), [Roadmap](ROADMAP.md), [Versionshistorie](CHANGELOG.md) und [englische Hauptdokumentation](README.md).

Open Gate RAW12 bleibt experimentell, native Machbarkeit unbestimmt. HDMI-HFR ist zurückgestellt, nicht als unmöglich verworfen. Native Task-Kontexte, Revisionseigentum, echte Motivverfolgung, Ressourcenintegration und physische Recovery sind offen.

Die historische Forschung und frühere Testzahlen bleiben in den verlinkten Fachkapiteln und der Versionshistorie erhalten. Es werden ausschließlich technische Erkenntnisse und Entwicklungsnachweise dokumentiert: kein Nikon-Code, keine Firmware, keine Binärmodule, keine Modellgewichte und keine privaten Rohprotokolle. Keine Installations- oder Sicherheitsgarantie.

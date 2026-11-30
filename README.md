![Thermia AI PRO banner](assets/banner.svg)

![Preview](https://img.shields.io/badge/version-v0.1.3-blue) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-OS-18BCF2) ![Local](https://img.shields.io/badge/analytics-local-green) ![Status](https://img.shields.io/badge/status-development%20preview-orange)

# Thermia AI Intelligence PRO

Local heat pump analytics and intelligent diagnostics for Thermia iTec XT and Home Assistant OS.

**Development preview: v0.1.3 — Dashboard Edition (2026-11-30)**

The goal is to understand how the heat pump and the house work together, using local operational data rather than cloud services.

## Current status

The HAOS app is running on the development system, collecting data at 60-second intervals and storing history in SQLite. The dashboard is operational and history has survived application updates. Extended validation is in progress.

| Area | Status |
| --- | --- |
| HAOS app and dashboard | Operational |
| DCM communication monitoring | Initial validation passed |
| Historical data collection | Active |
| Space heating, hot water and defrost separation | Implemented; live cycle validation pending |
| Adaptive models and anomaly detection | Planned |

## Dashboard

![Home Assistant dashboard concept](assets/dashboard-concept.svg)

*Illustrative dashboard concept, not a live screenshot. Learned AI recommendations are planned.*

Health, Compressor, House, Heating, Hot Water, Defrost, AI Memory and Advisor panels, plus technical diagnostics. The current Advisor reports collection status; it does not yet generate learned recommendations.

## Architecture

![Local data architecture](assets/architecture.svg)

Thermia iTec XT → RS485/DCM → ESP32-S3 gateway → Home Assistant → Thermia AI PRO → SQLite and dashboard.

The analytics app reads existing Home Assistant entities. It does not generate additional RS485 traffic or issue parameter writes. The existing gateway firmware and its write controls remain separate projects.

## Development principles

- Local processing and persistent history.
- Separate space heating, domestic hot water and defrost analysis.
- Preserve stable DCM communication.
- Distinguish observed measurements from inferred or learned values.
- No automatic heat pump control.

An active bus alone does not establish freshness of every individual sensor value.

## AI & Machine Learning vision

Thermia AI PRO aims to learn the relationship between outdoor conditions, house temperature and heat pump operation using persistent local history.

- **House intelligence:** thermal inertia, cooling and recovery.
- **Heating intelligence:** adaptive heating baselines and heating curve assessment.
- **Compressor intelligence:** modulation patterns, cycle statistics and anomaly detection.
- **Hot water and defrost intelligence:** independent operational baselines.
- **Predictive analytics:** future temperature and heating-demand estimates with confidence indicators.
- **AI Advisor:** understandable, read-only recommendations.

The planned approach starts with interpretable regression and adaptive statistical models on the HAOS host. No cloud AI or automatic control is required.

Read the full [AI and Machine Learning design](docs/machine-learning.md). These capabilities are planned; v0.1.3 is the data collection and dashboard foundation.

## Next steps

Historical charts, compressor cycle statistics, operating-mode durations, thermal house modelling, anomaly detection and intelligent daily summaries.

See [CHANGELOG](CHANGELOG.md), [ROADMAP](ROADMAP.md) and [architecture](docs/architecture.md).

## Related projects

- [Thermia iTec DCM ESPHome](https://github.com/Korsberg/thermia-itec-dcm-esphome) — companion gateway firmware project.
- [OpenDCM](https://github.com/Korsberg/OpenDCM) — related DCM project.
- [Home Assistant](https://www.home-assistant.io/) — local home automation platform.
- [ESPHome](https://esphome.io/) — ESP32 firmware platform.

## Availability

This repository currently documents the development preview. Installable source code and releases will be published after review. It is not yet a Home Assistant app repository ready for installation.

Independent community project; not an official Thermia product.

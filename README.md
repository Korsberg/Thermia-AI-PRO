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

Health, Compressor, House, Heating, Hot Water, Defrost, AI Memory and Advisor panels, plus technical diagnostics. The current Advisor reports collection status; it does not yet generate learned recommendations.

## Architecture

Thermia iTec XT → RS485/DCM → ESP32-S3 gateway → Home Assistant → Thermia AI PRO → SQLite and dashboard.

The analytics app reads existing Home Assistant entities. It does not generate additional RS485 traffic or issue parameter writes. The existing gateway firmware and its write controls remain separate projects.

## Development principles

- Local processing and persistent history.
- Separate space heating, domestic hot water and defrost analysis.
- Preserve stable DCM communication.
- Distinguish observed measurements from inferred or learned values.
- No automatic heat pump control.

An active bus alone does not establish freshness of every individual sensor value.

## Next steps

Historical charts, compressor cycle statistics, operating-mode durations, thermal house modelling, anomaly detection and intelligent daily summaries.

See [CHANGELOG](CHANGELOG.md), [ROADMAP](ROADMAP.md) and [architecture](docs/architecture.md).

## Availability

This repository currently documents the development preview. Installable source code and releases will be published after review. It is not yet a Home Assistant app repository ready for installation.

Independent community project; not an official Thermia product.

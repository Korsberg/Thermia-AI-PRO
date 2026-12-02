![Thermia AI PRO banner](assets/banner.svg)

![Preview](https://img.shields.io/badge/version-v0.5.0%20experimental-blue) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-OS-18BCF2) ![Local](https://img.shields.io/badge/analytics-local-green) ![Status](https://img.shields.io/badge/status-development%20preview-orange)

# Thermia AI Intelligence PRO

Local heat pump analytics and intelligent diagnostics for Thermia iTec XT and Home Assistant OS.

**Development preview: v0.5.0 experimental — local machine learning (2026-12-02)**

The goal is to understand how the heat pump and the house work together, using local operational data rather than cloud services.

## Current status

v0.5.0 experimental is running on the development HAOS system with persistent SQLite history and a 60-second collection interval. Training awaits sufficient history; field performance remains unvalidated.

| Area | Status |
| --- | --- |
| HAOS app and dashboard | Operational |
| Digital Twin XT10 | Operational; schematic, not verified physical piping |
| Historical charts | 24 hours, 7 days and 30 days |
| Heating curve assessment | Implemented; requires sufficient varied observations |
| Compressor and operating-mode statistics | Implemented |
| Hot water and TOP-UP status | Displayed; TOP-UP is a candidate field |
| Local Swedish AI Assistant | Rule-based, no LLM or external calls |
| Personal 24-hour report | Implemented |
| Energy integration | Supported; individual mappings and live validation required |
| Offline documentation | Documentation / Help link available |
| Experimental machine-learning models | Implemented; training requires sufficient history and temperature variation |
| Notifications | Planned |

## Dashboard

### v0.5.0 experimental dashboard

![v0.5.0 experimental dashboard](assets/screenshots/thermia-ai-pro-v0.5.0.png)

### v0.4.1 dashboard gallery

Five dashboard images supplied by the project owner (December 2, 2026).

![Digital Twin XT10](assets/screenshots/ChatGPT%20Image%20Dec%202%2C%202026%2C%2008_33_06%20AM.png)

![Heating curve and AI Assistant](assets/screenshots/ChatGPT%20Image%20Dec%202%2C%202026%2C%2008_32_03%20AM.png)

![Personal operating overview](assets/screenshots/ChatGPT%20Image%20Dec%202%2C%202026%2C%2008_32_26%20AM.png)

![AI Memory and historical charts](assets/screenshots/ChatGPT%20Image%20Dec%202%2C%202026%2C%2008_32_36%20AM.png)

![AI Advisor and diagnostics](assets/screenshots/ChatGPT%20Image%20Dec%202%2C%202026%2C%2008_32_44%20AM.png)

The current dashboard includes the Digital Twin, fan speed, compressor frequency, condenser temperatures, heating and tank temperatures, heating curve assessment, AI Assistant, personal operating overview, AI Memory, historical charts and technical diagnostics.

### Live development validation — 2026-12-02

The installed v0.4.1 dashboard displayed the following observations over the latest 24 hours:

- 1,430 accepted samples; zero observed internal gaps.
- 10 observed compressor starts, 11 compressor periods and approximately 11.3 hours of sampled compressor operation.
- 13 space-heating periods, two hot-water periods and zero defrost periods.
- Room temperature range: 20.5–20.9 °C.
- Bus OK and zero reported dropped frames at the screenshot time.

These are observations from one installation, not general performance guarantees. Sampling and window boundaries may hide transitions. The heating curve assessment correctly withheld advice because its available observations lacked outdoor-temperature variation.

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

## Experimental local machine learning in v0.5.0

The four models are trained locally without automatic control of the heat pump:

| Model | Experimental task |
| --- | --- |
| Linear Regression | Estimates supply temperature using outdoor, room and target temperatures. |
| Gradient Boosting | Estimates supply temperature using nonlinear relationships. |
| Random Forest | Estimates compressor frequency from those temperatures. |
| Isolation Forest | Flags unusual combinations of temperatures and compressor frequency; a flag is not a diagnosis. |

Training uses up to 10,000 valid space-heating samples, at most daily in normal operation, with one computation thread. It requires at least 500 samples spanning seven days and 3 °C of outdoor-temperature variation in the training portion. The newest 20% is held out chronologically for validation. Model status shows validation error or anomaly fraction. The results are experimental, and real-world performance remains unvalidated. The assistant is separate, rule-based and local; no Qwen model is included.

## AI & Machine Learning vision

Thermia AI PRO aims to learn the relationship between outdoor conditions, house temperature and heat pump operation using persistent local history.

- **House intelligence:** thermal inertia, cooling and recovery.
- **Heating intelligence:** adaptive heating baselines and heating curve assessment.
- **Compressor intelligence:** modulation patterns, cycle statistics and anomaly detection.
- **Hot water and defrost intelligence:** independent operational baselines.
- **Predictive analytics:** future temperature and heating-demand estimates with confidence indicators.
- **AI Advisor:** understandable, read-only recommendations.

The planned approach starts with interpretable regression and adaptive statistical models on the HAOS host. No cloud AI or automatic control is required.

Read the full [AI and Machine Learning design](docs/machine-learning.md). The broader capabilities described there remain a vision. The experimental v0.5.0 implementation above is narrower and requires field validation.

## Next steps

Further validate energy mappings, thermal house modelling, adaptive anomaly detection, predictive analytics and optional notifications. The current experimental build does not use a language model.

See [CHANGELOG](CHANGELOG.md), [ROADMAP](ROADMAP.md) and [architecture](docs/architecture.md).

## Related projects

- [Thermia iTec DCM ESPHome](https://github.com/Korsberg/thermia-itec-dcm-esphome) — companion gateway firmware project.
- [OpenDCM](https://github.com/Korsberg/OpenDCM) — related DCM project.
- [Home Assistant](https://www.home-assistant.io/) — local home automation platform.
- [ESPHome](https://esphome.io/) — ESP32 firmware platform.

## Availability

> **Public release coming later.** Thermia AI PRO is currently undergoing live testing and validation on the development HAOS system. The source code and downloadable installation ZIP will be published after installation, sensor mapping and upgrade procedures have been validated for other users. No release date has been announced.

This repository currently provides documentation and development progress. It is not yet an installable Home Assistant app repository.

Independent community project; not an official Thermia product.

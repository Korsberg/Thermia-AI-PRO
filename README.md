![Thermia AI PRO banner](assets/banner.svg)

![Version](https://img.shields.io/badge/version-v0.6.2-blue) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-OS-18BCF2) ![Local](https://img.shields.io/badge/analytics-local-green) ![Status](https://img.shields.io/badge/status-development%20preview-orange)

# Thermia AI Intelligence PRO

Local analytics and machine learning for the Thermia iTec XT10 heat pump in Home Assistant OS.

Thermia AI PRO learns how **your** heat pump and **your** house behave from their own measurements. It explains what it finds and gives advice. It never controls the heat pump.

**Development preview: v0.6.2 (2026-12-03)**. The app was rewritten from scratch in v0.6.0 and has been running on the development installation since 3 December 2026. Its models are now learning from real data.

## What it does

| Area | v0.6.2 |
| --- | --- |
| Data collection | Every 60 s. Heat-pump values are stored only while the bus is verified (Bus OK, increasing frame counter, fresh frame). Electricity meter, price and humidity are stored even when it is not. |
| Energy | kWh per hour and day, split into space heating and hot water. Cost uses the price that applied at the time. Energy used while the app is not collecting (restarts, up to 2 h) is still counted from the meter. |
| Energy signature | Daily kWh against outdoor temperature: what each degree colder costs. Flags days that deviate. |
| Hourly consumption model | Gradient Boosting predicts hourly kWh. Used for "today vs expected". Validated against a simple rule of thumb. |
| House model | Grey-box thermal model: time constant, how fast the house cools down without heat, kWh needed to store +1 °C. |
| Heating curve analysis | Shows whether the room drifts from its setpoint as it gets colder, i.e. whether the curve is too flat or too steep. |
| Electricity price advice | Uses 15-minute prices including fees. Shows whether preheating before the most expensive hours pays off, with heat losses included, and when hot water is cheapest to heat. |
| Defrost | Learns a normal defrost rate per outdoor-temperature band and flags unusual days. |
| Compressor | Starts, runtime and short cycles. |
| Gateway health | Bus coverage, dropped frames, heap and frame age, plus an Isolation Forest anomaly model. |
| Assistant | Swedish, local and rule-based. Answers with your own numbers. No language model, nothing leaves the house. |
| AI report | A text summary to paste into an AI chat or a GitHub issue for deeper analysis. |
| Home Assistant sensors | Optional `sensor.thermia_ai_*` entities (energy today, deviation, time constant, kWh per degree, warnings, price advice). |

All models run locally on the HAOS host using one CPU thread and are retrained every six hours. The **Learning** tab shows how far each model has come. As a rule of thumb, the energy models are ready after about a week, and the house model and curve analysis become reliable after two to three weeks of varied weather.

## Dashboard

The app opens as a panel in Home Assistant through ingress. The user interface is in Swedish.

> The screenshots below were rendered with **simulated test data** (25 days of a synthetic house and heat pump) during development of v0.6.0. They show the layout, not measurements from a real installation.

**Overview:** findings and advice, the XT10 digital twin and the last 48 hours.

![Overview](assets/screenshots/v0.6.0-overview.png)

**Energy:** daily consumption split into heating and hot water, daily cost, the energy signature and the hourly model.

![Energy](assets/screenshots/v0.6.0-energy.png)

**House:** thermal model, heating curve analysis and room temperature against setpoint.

![House](assets/screenshots/v0.6.0-house.png)

**Electricity price:** the coming 24 hours with the cheapest and most expensive hours, and advice.

![Electricity price](assets/screenshots/v0.6.0-electricity-price.png)

**Hot water and operation:** hot-water cycles, kWh per cycle, start hours, defrost baseline and compressor statistics.

![Hot water and operation](assets/screenshots/v0.6.0-hot-water-and-operation.png)

**Learning:** what the models have learned so far.

![Learning](assets/screenshots/v0.6.0-learning.png)

## Architecture

![Local data architecture](assets/architecture.svg)

Thermia iTec XT10 → RS485/DCM → ESP32-S3 gateway ([firmware project](https://github.com/Korsberg/thermia-itec-dcm-esphome)) → Home Assistant → Thermia AI PRO → its own SQLite database and dashboard.

- The app reads Home Assistant states through the Supervisor API. It does not call HA services and never uses the Home Assistant recorder database.
- It creates no RS485 traffic and never writes heat-pump parameters. The gateway's manual write controls are a separate project.
- Its only optional write is updating its own `sensor.thermia_ai_*` states.

The app is built from these modules:

| Module | Responsibility |
| --- | --- |
| `collector` | Entity discovery, validation and bus verification |
| `store` | SQLite schema 2, migration with automatic backup, retention |
| `analytics` | Hourly and daily aggregation, cycles, energy signature, house model, curve, defrost, price advice |
| `models` | scikit-learn models (Gradient Boosting, Isolation Forest), periodic training |
| `insights` | Combines all results into findings and learning progress |
| `assistant` | Swedish question answering and the AI report |
| `web` | Offline ingress dashboard (no external resources) |

## Limits

- There is no flow meter, so delivered heat and COP cannot be measured. The house model therefore works in kWh of **electricity**, with the heat pump's efficiency included.
- Sun, a wood stove, airing and guests appear as noise. Advice is based on averages over many days.
- All recommendations are advisory. To try one, change the setting yourself on the heat pump or with the gateway's write controls.

Read more in [AI and machine learning](docs/machine-learning.md), the [CHANGELOG](CHANGELOG.md) and the [ROADMAP](ROADMAP.md).

## Related projects

- [Thermia iTec DCM ESPHome](https://github.com/Korsberg/thermia-itec-dcm-esphome): the companion gateway firmware.
- [OpenDCM](https://github.com/Korsberg/OpenDCM): a related DCM project.
- [Home Assistant](https://www.home-assistant.io/) and [ESPHome](https://esphome.io/).

## Availability

> **Public release coming later.** Thermia AI PRO is being tested on the development HAOS system. The source code and installation ZIP will be published once installation, sensor mapping and upgrades have been validated for other users. No release date has been announced.

This repository currently holds documentation and development progress. It is not yet an installable Home Assistant app repository.

This is an independent community project, not an official Thermia product.

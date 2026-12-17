![Thermia AI PRO banner](assets/banner.svg)

![Version](https://img.shields.io/badge/version-v0.8.0-blue) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-OS-18BCF2) ![Local](https://img.shields.io/badge/analytics-local-green) ![Status](https://img.shields.io/badge/status-development%20preview-orange)

# Thermia AI Intelligence PRO

Local analytics and machine learning for the Thermia iTec XT10 heat pump in Home Assistant OS.

Thermia AI PRO learns how **your** heat pump and **your** house behave from their own measurements. It explains what it finds and gives advice. It never controls the heat pump.

**Development preview: v0.8.0 (2026-12-17)**. The app was rewritten from scratch in v0.6.0 and has been running on the development installation since 3 December 2026. Its models are now learning from real data, and the energy models have reached their minimum requirements on real measurements.

## What it does

| Area | v0.8.0 |
| --- | --- |
| Data collection | Every 60 s. Heat-pump values are stored only while the bus is verified (Bus OK, increasing frame counter, fresh frame). Electricity meter, price and humidity are stored even when it is not. |
| Energy | kWh per hour and day, split into space heating and hot water. Cost uses the price that applied at the time. Energy used while the app is not collecting (restarts, up to 2 h) is still counted from the meter. |
| Energy signature | Daily kWh against outdoor temperature: what each degree colder costs. Flags days that deviate. |
| Hourly consumption model | Gradient Boosting predicts hourly kWh. Used for "today vs expected". Validated against a simple rule of thumb. |
| House model | Time constant measured on hours when space heating is off (free cooling), with an uncertainty range; kWh needed to store +1 °C from the energy signature. Not approved until there are enough such hours. |
| Forecast | The weather entity's hourly forecast run through the hourly model: the heat pump's expected kWh for the rest of today, tomorrow and tomorrow evening 16–22, with cost and uncertainty. Each day's forecast is compared with the outcome. |
| Setback analysis | For the heat pump's calendar 4 temperature setback: a model trained on hours without setback predicts what heating would have used. Each setback shows saved, extra during recovery and net kWh and SEK over the following day, with an uncertainty. Says "no clear difference yet" until the effect is larger than the uncertainty. |
| Heating curve analysis | Shows whether the room drifts from its setpoint as it gets colder, i.e. whether the curve is too flat or too steep. Setback and recovery hours are left out. |
| Radiator model | A physics-based model of the radiators and the house, fitted to stable hours of space heating. It calculates the supply temperature needed to hold the room sensor's setpoint from −20 to +10 °C outdoors and compares it with what the pump delivered in hours of near-continuous heating. CURVE and the setpoint stay fixed; it suggests the local adjustments CURVE +5, 0 and −5, at most ±2 °C per step. |
| Room temperature and cost | What ±1–2 °C indoors costs for this house per day and per month, from the energy signature. |
| Usage vs price | For heating and hot water separately: average price paid against the day's average, and the share bought in each day's most expensive quarter of hours. For hot water it also shows what the same charges would have cost in the cheapest hours. |
| Hot-water start/stop | Measured start and stop temperature from the latest normal charges, hysteresis, kWh per degree, cooling between charges and TOP-UP share, with suggested changes after six full charges. Extra charges (the TOP-UP function, legionella) are recognised by the TOP-UP flag or against the learned normal stop level, so they follow a changed max setting, and are reported separately with their energy. The immersion heater is tracked separately from its own flags and runtime counters (see below). |
| Immersion heater | The three suspected heater-step flags are shown one by one, with a list of observed active periods. They are labelled as candidates, not as proven heater operation. If a flag is missing, the combined signal is shown as unknown instead of off, and gaps in collection are marked as uncertain. |
| Defrost counter | A candidate value that appears to be compressor runtime since the last defrost, with a chart. It is labelled as a candidate until confirmed. |
| Circulation pumps | The two local candidate values for the condenser pump and the heating-circuit pump, stored in the history and shown as hourly means over the last seven days. They are percentages, not measured flow. |
| Curve changes | Observed changes to CURVE and the three local curve points are logged as events, so before/after comparisons are possible. Changes made while collection was down can be missed. The app does not change anything. |
| Electricity price advice | Uses all known 15-minute prices including fees: the rest of today, and tomorrow once it is published at about 13:00. Shows whether preheating (within 12 h) before the most expensive hours pays off, with heat losses included (only with an approved house model), and the cheapest time to heat hot water within 24 h before it. |
| Defrost | Learns a normal defrost rate per outdoor-temperature band and flags unusual days. |
| Compressor | Starts, runtime and short cycles. |
| Gateway health | Bus coverage, dropped frames, heap and frame age, plus an Isolation Forest anomaly model. |
| Assistant | Swedish, local and rule-based. Answers with your own numbers. No language model, nothing leaves the house. |
| AI report | A text summary to paste into an AI chat or a GitHub issue for deeper analysis. |
| Home Assistant sensors | Optional `sensor.thermia_ai_*` entities (energy today, deviation, time constant, kWh per degree, net setback saving, forecast for tomorrow, warnings, price advice). |

All models run locally on the HAOS host using one CPU thread and are retrained every six hours. The **Learning** tab shows how far each model has come and separates *data available* from *model approved*: a model whose fitted parameters are implausible is not used, even when it has enough data. As a rule of thumb, the energy models are ready after about a week, and the house model and curve analysis become reliable after two to three weeks of varied weather.

## Dashboard

The app opens as a panel in Home Assistant through ingress. The user interface is in Swedish.

### Real installation, 17 December 2026

These screenshots are from the development installation on 17 December 2026, four days into the weekday setback test, with gateway firmware V74.

**Overview (v0.7.8):** the digital twin with the values from firmware V74: outdoor unit and refrigerant circuit (hot gas, high pressure, refrigerant 1 and 2, expansion valve, current), the hot-water valve direction, hot-water tank, heating-circuit buffer tank, radiators with ΔT, degree minutes, the calendar 4 setback state, the active alarm and mode lamps. The compressor is idle, so both ΔT values are marked as idle.

![Overview, real installation](assets/screenshots/real-2026-12-17-overview.png)

**House (v0.7.4):** the house model is not approved yet. Space heating never stops completely during the setback, so there are no free-cooling hours. The old regression is rejected (τ 1802 h, 1 % worse than the mean). The setback analysis is preliminary after three morning setbacks: 0.9 ± 2.4 kWh net per setback, no clear difference yet. The radiator model is fitted to normal hours only.

![House, real installation](assets/screenshots/real-2026-12-17-house.png)

**Learning (taken with v0.7.2, same state):** the energy signature, hourly model, radiator model and setback analysis have enough data; the house model has none of the 30 hours without space heating it needs.

![Learning, real installation](assets/screenshots/real-2026-12-17-learning.png)

### All tabs (simulated data)

> The screenshots below were rendered with **simulated test data** (35 days of a synthetic house and heat pump with a weekday morning setback from day 15) during development of v0.7.8. They show the layout, not measurements from a real installation.

**Overview:** findings and advice, the XT10 digital twin and the last 48 hours.

![Overview](assets/screenshots/v0.7.8-overview.png)

**Energy:** daily consumption split into heating and hot water, daily cost, the energy signature and the hourly model.

![Energy](assets/screenshots/v0.7.8-energy.png)

**House:** house model, heating curve analysis, the setback analysis with saved, recovery and net energy per setback, the radiator model with suggested local curve adjustments, the cost of room temperature, and room temperature against the setpoint.

![House](assets/screenshots/v0.7.8-house.png)

**Electricity price:** the coming 24 hours with the cheapest and most expensive hours, advice, and how heating and hot water line up with the price.

![Electricity price](assets/screenshots/v0.7.8-electricity-price.png)

**Hot water and operation:** hot-water cycles and start/stop temperatures, kWh per cycle, start hours, defrost baseline and compressor statistics.

![Hot water and operation](assets/screenshots/v0.7.8-hot-water-and-operation.png)

**Learning:** what the models have learned so far.

![Learning](assets/screenshots/v0.7.8-learning.png)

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
| `analytics` | Hourly and daily aggregation, cycles, energy signature, house model, curve and radiator model, defrost, hot-water start/stop, usage vs price, price advice |
| `models` | scikit-learn models (Gradient Boosting, Isolation Forest), periodic training |
| `insights` | Combines all results into findings and learning progress |
| `assistant` | Swedish question answering and the AI report |
| `web` | Offline ingress dashboard (no external resources) |

## Gateway firmware

Thermia AI PRO reads the values that the [gateway firmware](https://github.com/Korsberg/thermia-itec-dcm-esphome) publishes to Home Assistant. v0.7.8 is tested with firmware **V74** (17 December 2026).

| Feature in AI PRO | Needs from the firmware |
| --- | --- |
| Core analytics (energy, models, hot water, defrost) | Bus OK, frame counter, frame age, temperatures, operating flags, compressor frequency |
| Setback analysis | Calendar 4 period texts and the setback-active flag 06E1, setback temperature 03E8 (V62 or later; calendar sessions stable from V62) |
| Digital twin, refrigerant circuit and valves | Hot gas, high pressure, refrigerant 1 and 2, outdoor-unit current and ambient sensor, hot-water valve 07DD b0, four-way valve and flow switch candidates, degree minutes, supply setpoint candidate, active alarm 085F, buffer tank, weighted hot-water temperature and hot-water mode (V74) |

Values that the firmware does not publish are shown as unknown; nothing else stops working. Values labelled *candidate* in the dashboard come from registers whose meaning is not fully verified. The hot-water valve flag (07DD b0) is confirmed on the development installation.

## Limits

- There is no flow meter, so delivered heat and COP cannot be measured. The house model therefore works in kWh of **electricity**, with the heat pump's efficiency included. The circulation-pump percentages are not a flow measurement, so they do not change this.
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

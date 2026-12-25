![Thermia AI PRO banner](assets/banner.svg)

![Version](https://img.shields.io/badge/version-v0.7.21.3-blue) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-OS-18BCF2) ![Local](https://img.shields.io/badge/analytics-local-green) ![Status](https://img.shields.io/badge/status-development%20preview-orange)

# Thermia AI Intelligence PRO

Local analytics and machine learning for the Thermia iTec XT10 heat pump in Home Assistant OS.

Thermia AI PRO learns how **your** heat pump and **your** house behave from their own measurements. It explains what it finds and gives advice. It never controls the heat pump.

**Development preview: v0.7.21.3 (2026-12-25)**. The app was rewritten from scratch in v0.6.0 and has been running on the development installation since 3 December 2026. Its models learn from real data. Forecasts are stored before the outcome and checked afterwards. Raw minute history is kept unless thinning is opted in.

## Safety

The app is **100 % read-only** towards the heat pump and the rest of the house.

- It never controls the heat pump and never writes heat-pump parameters.
- It does not change the ESP32 gateway, RS485 traffic, DCM behaviour, PS-LITE or Home Assistant automations.
- It creates no extra RS485 traffic. The gateway's manual write controls are a separate project.
- It runs locally on the Home Assistant host. No cloud service and no language model are used. Nothing leaves the house.
- Its only optional write is updating its own `sensor.thermia_ai_*` states.
- Rollback is a Home Assistant backup of the app and its data. Schema 2 is unchanged from v0.6.0. Stop the app before restoring. Do not restore only the database file while the app is running. Avoid rolling back to v0.7.20 or earlier: those versions thin history automatically.

## What it does

| Area | v0.7.21.3 |
| --- | --- |
| Data collection | Every 60 s. Heat-pump values are stored only while the bus is verified (Bus OK, increasing frame counter, fresh frame). Electricity meter, price and humidity are stored even when it is not. Impossible values, spikes and false counter readings are treated as unknown in the analysis; the database itself is not rewritten. |
| History | Raw minute history is kept. `thin_old_data` is `false` by default. Opt-in thinning requires a verified backup and a fresh snapshot under the write lock before any delete. |
| Energy | kWh per hour and day, split into space heating and hot water. Cost uses the price that applied at the time. Energy used while the app is not collecting is counted from the meter; gaps longer than 2 h are spread evenly and marked as estimated. Days without a measurement are shown as unknown, not as zero. |
| Energy signature | Daily kWh against outdoor temperature: what each degree colder costs. Flags days that deviate. Partly measured days are scaled to 24 h without counting gap energy twice. |
| Hourly consumption model | Rule of thumb, Ridge, Gradient Boosting, Random Forest and Extra Trees are compared with 4-fold chronological validation. The last 20 % is an untouched final test. The simplest adequate model is used. An 80 % interval comes from real forecast errors. Used for "today vs expected". |
| Forecasts | Before each hour starts, the shown model, the best tree model, Ridge, the rule of thumb and persistence are stored for the next hour and for 24 hours ahead. The row cannot be changed afterwards. MAE, bias, MAPE and interval hit rate are followed over time. |
| AI Self-Check | Frozen 1-hour and 24-hour outcomes for the shown model: latest 7 complete days against the previous 28. Grey, green, yellow or red. A warning appears on Overview, Advice, Forecasts and in the Assistant. Green means stable against its own history, not a guarantee. |
| House model | Time constant from free cooling on stops of 40 minutes or more, with an uncertainty range; kWh needed to store +1 °C from the energy signature. A physics-based RC model is shown as a hypothesis. Free cooling, the RC model and the energy signature are cross-checked. The RC model also reports a separate ±30 % COP scenario interval. |
| Setback analysis | For the heat pump's calendar 4 temperature setback: a model trained on hours without setback predicts what heating would have used. Each setback shows saved, extra during recovery and net kWh and SEK over the following day, with an uncertainty. Advice stays a hypothesis until the effect is larger than the uncertainty. |
| Advice | One Recommendations card. Each item shows action, reason, SEK per month with an interval, certainty, comfort impact and how it will be followed up. Evidence is marked Measured, Model or Assumption. Weak data gives "No advice yet". |
| Follow-up | Logged changes to CURVE points, room setpoint and hot-water start/stop are compared 10 days before and after, weather-normalised. A setting must be read twice in a row before it is logged. |
| Heating curve and Curve tab | Room drift against outdoor temperature, verification of CURVE +5, 0 and −5, comfort guard, and the radiator model's suggested local adjustments. CURVE and the setpoint stay fixed. Suggestions are at most ±2 °C per step. |
| Radiator model | A physics-based model of the radiators and the house, fitted to stable hours of space heating. It calculates the supply temperature needed to hold the room sensor's setpoint from −20 to +10 °C outdoors and compares it with what the pump delivered. No suggestion is given when the after-test is poor. |
| Room temperature and cost | What ±1–2 °C indoors costs for this house per day and per month, from the energy signature. |
| Usage vs price | For heating and hot water separately: average price paid against the day's average, and the share bought in each day's most expensive quarter of hours. Costs are valuations (energy × price), not invoices. When battery or solar supplies the load, this is not the amount actually paid. |
| Battery & heat | Read-only PS-LITE context: night span, charge window, no-import, stored decision, battery level and power. Car connection, charging mode and power are shown separately. The profitability formula is recomputed and compared with the installed sensors. Nothing is written to the battery, calendar or pump. |
| Hot-water start/stop | Measured start and stop temperature from the latest normal charges, hysteresis, kWh per degree, cooling between charges and TOP-UP share. Extra charges are recognised by the TOP-UP flag or against the learned normal stop level and reported separately. Combined suggestions live under Advice. |
| Immersion heater | The three suspected heater-step flags are shown one by one, with observed active periods. They are labelled as candidates. If a flag is missing, the combined signal is shown as unknown instead of off. |
| Defrost counter | A candidate value that appears to be compressor runtime since the last defrost, with a chart. Labelled as a candidate until confirmed. |
| Circulation pumps | Candidate percentages for the condenser pump and the heating-circuit pump. They are not measured flow and never raise a maintenance flag. |
| Curve changes | Observed changes to CURVE and the three local curve points are logged after two consecutive valid readings. Changes made while collection was down can be missed. The app does not change anything. |
| Electricity price advice | Uses all known 15-minute prices including fees. Shows whether preheating before the most expensive hours pays off (only with an approved house model) and the cheapest time to heat hot water. |
| Maintenance | After a 28-day reference, the last 14 days are compared: heat per day, compressor power, ΔT, defrost and hot water. A flag is a reason to look, not a proven fault. |
| Defrost | Learns a normal defrost rate per outdoor-temperature band and flags unusual days. |
| Compressor | Starts, runtime and short cycles. |
| Gateway health | Bus coverage, dropped frames, heap and frame age, plus an Isolation Forest anomaly model that judges only hours it was not trained on. Data quality and gateway figures per day are listed on Health. |
| Assistant | Swedish, local and rule-based. Answers with your own numbers, including the self-check. No language model, nothing leaves the house. |
| AI report | A text summary to paste into an AI chat or a GitHub issue for deeper analysis. |
| Home Assistant sensors | Optional `sensor.thermia_ai_*` entities (energy today, deviation, time constant, kWh per degree, net setback saving, warnings, price advice, recommendation count, curve advice, hot-water advice). |

All models run locally on the HAOS host using one CPU thread and are retrained every six hours. Analysis and training run at lower priority so collection and the dashboard stay responsive. The **Learning** tab shows how far each model has come and separates *data available* from *model approved*. The **Models** tab shows every compared candidate, which one is used and why. As a rule of thumb, the energy models are ready after about a week, and the house model and curve analysis become reliable after two to three weeks of varied weather. A verdict that ML beats Ridge, the rule of thumb and persistence needs at least 28 days of stored forecasts.

## Dashboard

The app opens as a panel in Home Assistant through ingress. The user interface is in Swedish. Current tabs: Overview, Advice, Energy, Battery & heat, House, Curve, Models, Forecasts, Maintenance, Electricity price, Hot water and operation, Assistant, Learning, Health.

### Real installation, 17 December 2026

These screenshots are from the development installation on 17 December 2026, four days into the weekday setback test, with gateway firmware V74. They predate the Advice, Battery & heat, Curve, Models, Forecasts and Maintenance tabs.

**Overview (v0.7.8):** the digital twin with the values from firmware V74: outdoor unit and refrigerant circuit (hot gas, high pressure, refrigerant 1 and 2, expansion valve, current), the hot-water valve direction, hot-water tank, heating-circuit buffer tank, radiators with ΔT, degree minutes, the calendar 4 setback state, the active alarm and mode lamps. The compressor is idle, so both ΔT values are marked as idle.

![Overview, real installation](assets/screenshots/real-2026-12-17-overview.png)

**House (v0.7.4):** the house model is not approved yet. Space heating never stops completely during the setback, so there are no free-cooling hours. The old regression is rejected (τ 1802 h, 1 % worse than the mean). The setback analysis is preliminary after three morning setbacks: 0.9 ± 2.4 kWh net per setback, no clear difference yet. The radiator model is fitted to normal hours only.

![House, real installation](assets/screenshots/real-2026-12-17-house.png)

**Learning (taken with v0.7.2, same state):** the energy signature, hourly model, radiator model and setback analysis have enough data; the house model has none of the 30 hours without space heating it needs.

![Learning, real installation](assets/screenshots/real-2026-12-17-learning.png)

### All tabs (simulated data)

> The screenshots below were rendered with **simulated test data** (35 days of a synthetic house and heat pump with a weekday morning setback from day 15) during development of v0.7.8. They show the layout of those tabs, not measurements from a real installation, and not the tabs added from v0.7.10 onwards.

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
- The dashboard answers only Home Assistant ingress.

The app is built from these modules:

| Module | Responsibility |
| --- | --- |
| `collector` | Entity discovery, validation and bus verification |
| `store` | SQLite schema 2, migration with automatic backup, forecast table, retention only when opted in |
| `analytics` | Hourly and daily aggregation, cycles, energy signature, house model, curve and radiator model, defrost, hot-water start/stop, usage vs price, price advice |
| `models` / `ml` | Multi-model comparison (rule of thumb, Ridge, Gradient Boosting, Random Forest, Extra Trees), Isolation Forest, periodic training |
| `verify` | Immutable 1 h and 24 h forecast log and AI Self-Check |
| `insights` | Combines all results into findings, facts / hypotheses / verified conclusions, and learning progress |
| `assistant` | Swedish question answering and the AI report |
| `web` | Offline ingress dashboard (no external resources) |

## Gateway firmware

Thermia AI PRO reads the values that the [gateway firmware](https://github.com/Korsberg/thermia-itec-dcm-esphome) publishes to Home Assistant. The digital twin and setback analysis were documented against firmware **V74** (17 December 2026). Later gateway builds keep those same core, setback and twin entities:

- **V78** (field test 22 December 2026) adds hot-water cycle history, bus recovery and memory diagnostics. AI PRO does not need those extra diagnostics.
- **V80a** (25 December 2026) is a release candidate. Host tests pass; long-term field verification is still in progress. Extra V80a statistics and diagnostics are not required by AI PRO.

Values that the firmware does not publish are shown as unknown; nothing else stops working. Values labelled *candidate* in the dashboard come from registers whose meaning is not fully verified. The hot-water valve flag (07DD b0) is confirmed on the development installation.

| Feature in AI PRO | Needs from the firmware |
| --- | --- |
| Core analytics (energy, models, hot water, defrost) | Bus OK, frame counter, frame age, temperatures, operating flags, compressor frequency |
| Setback analysis | Calendar 4 period texts and the setback-active flag 06E1, setback temperature 03E8 (V62 or later; calendar sessions stable from V62) |
| Digital twin, refrigerant circuit and valves | Hot gas, high pressure, refrigerant 1 and 2, outdoor-unit current and ambient sensor, hot-water valve 07DD b0, four-way valve and flow switch candidates, degree minutes, supply setpoint candidate, active alarm 085F, buffer tank, weighted hot-water temperature and hot-water mode (V74 or later) |

## Limits

- There is no flow meter, so delivered heat and COP cannot be measured. The house model therefore works in kWh of **electricity**, with the heat pump's efficiency included. The RC model's ±30 % COP figures are a hypothetical scenario interval, not a measured COP. The circulation-pump percentages are not a flow measurement, so they do not change this.
- Sun, a wood stove, airing and guests appear as noise. Advice is based on averages over many days.
- No weather forecast is used. The 24-hour forecast uses the same local clock hour two calendar days earlier.
- All recommendations are advisory. To try one, change the setting yourself on the heat pump or with the gateway's write controls.
- An uncertain forecast must not be used as the only basis for advice.

Read more in [AI and machine learning](docs/machine-learning.md), the [CHANGELOG](CHANGELOG.md) and the [ROADMAP](ROADMAP.md).

## Related projects

- [Thermia iTec DCM ESPHome](https://github.com/Korsberg/thermia-itec-dcm-esphome): the companion gateway firmware.
- [OpenDCM](https://github.com/Korsberg/OpenDCM): a related DCM project.
- [Home Assistant](https://www.home-assistant.io/) and [ESPHome](https://esphome.io/).

## Availability

> **Public release coming later.** Thermia AI PRO is being tested on the development HAOS system. The source code and installation ZIP will be published once installation, sensor mapping and upgrades have been validated for other users. No release date has been announced.

This repository currently holds documentation and development progress. It is not yet an installable Home Assistant app repository.

This is an independent community project, not an official Thermia product.

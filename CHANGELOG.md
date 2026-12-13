# Changelog

These are development milestones. No downloadable releases are published in this repository yet.

## v0.7.0 (2026-12-10)

- Defrost counter: shows a candidate value that appears to be compressor runtime since the last defrost, with a chart. History starts at the upgrade.
- Immersion heater: the three suspected heater-step flags are shown one by one, with observed active periods and unknown boundaries where collection was interrupted.
- When a heater flag is missing, the combined signal is no longer treated as safely off. Earlier findings and advice based on the flag are marked as uncertain.
- The existing pump chart and database schema are kept. No calendar writing and no COP calculation were added.

## v0.6.9 (2026-12-08)

- Model status separates *data available* from *model approved*. A model that has enough data but implausible parameters is no longer shown as almost ready.
- Hours flagged by the gateway anomaly model show the underlying values without claiming a cause.
- The digital twin shows the firmware status for held (frozen) radiator-water values.
- The candidate values for the circulation pumps are stored in the observation history and shown as hourly means over the last seven days.
- Observed changes to CURVE and the three local curve points are logged as events. Changes made while collection was down can be missed. Nothing is controlled.

## v0.6.8 (2026-12-08)

- The digital twin shows the two local candidate values for the circulation pumps. Empty, invalid and unavailable values are shown as a dash.
- No database changes and no separate storage of pump values in this version. The register mappings are not verified, and the percentages are not measured flow.

## v0.6.7 (2026-12-04)

- The TOP-UP flag reads 0.0 or 1.1. It now counts as active above 0.5. Before, it only counted as active at exactly 1, so it was always read as off.

## v0.6.6 (2026-12-04)

- TOP-UP and the immersion heater are kept apart. TOP-UP, which has its own flag, is the hot-water function for extra charges and is used to recognise them. The immersion heater is read from the gateway's own flags (heater 1–3) and runtime counters (auxiliary 1–2).
- The Hot water tab shows the immersion heater's minutes over the last 14 days and its total runtime. A finding appears if it ran during the last day, as a warning from 30 minutes.
- The suggestion to lower the max temperature is based on measured immersion-heater operation during normal charges, not on the TOP-UP flag.

## v0.6.5 (2026-12-04)

- Hot water: extra charges (TOP-UP, legionella) are reported separately with their energy. They do not affect start/stop or the suggestions. A charge counts as extra if it ends at least 4 °C above the normal stop level, which is learned from the latest charges and therefore follows a changed max setting, or if the TOP-UP flag is on for most of the charge.
- Hot water: start and stop are taken from the latest eight normal charges, so a changed setting shows within a couple of days. Charges per day are divided by the history actually available.
- Radiator model: the delivered supply is taken only from hours with at least 48 minutes of space heating, so it is comparable with the model's continuous operation. Points where the pump cycles get no suggestion. Suggestions are at most ±2 °C per step.
- Electricity price: all known prices are used, including tomorrow's once published. Preheating looks within 12 h, and hot water within 24 h, before the most expensive block.
- The temperature chart axis shows two decimals when the range is small.

## v0.6.4 (2026-12-04)

- Radiator model (House tab). It is fitted to stable hours of space heating and calculates the supply temperature this house needs to hold the room sensor's setpoint from −20 to +10 °C outdoors, then compares it with what the pump delivered. CURVE and the setpoint stay fixed. The model suggests changes to the local adjustments CURVE +5, 0 and −5 (at most ±5 °C), and only when the difference is at least 1.5 °C. Below −5 °C only CURVE and MAX apply, so the need there is shown as information.

## v0.6.3 (2026-12-04)

- Usage vs price (Electricity price tab), for heating and hot water separately: kWh, cost, average price paid against the day's average, and the share bought in each day's most expensive quarter of hours. For hot water it also shows what the same charges would have cost in each day's cheapest two-hour block, and the usual start hours.
- Hot-water start/stop (Hot water tab): measured start and stop temperature on whichever tank sensor moves most, plus hysteresis, kWh per degree, cooling between charges and TOP-UP share. Suggestions appear after six full charges. If the sensor barely moves, the app says the suggestions are uncertain.
- Room temperature and cost (House tab): what ±1–2 °C indoors costs per day and per month for this house.
- New assistant questions about room temperature, hysteresis and usage against price.
- The dashboard is shown immediately at start-up.

## v0.6.2 (2026-12-03)

- Energy used during a collection gap (an app or Home Assistant restart, up to 2 h) is now counted in the daily totals and cost. It is spread evenly over the gap and does not count as coverage, so the models still skip those hours.
- The 24-hour coverage is calculated over exactly the last 24 hours. It previously showed about 96 % in the middle of an hour.
- The dashboard shows "no contact with Home Assistant" while HA is unreachable, instead of keeping the last green status.
- The house model tries both 3- and 6-hour windows and keeps the one that validates best. If the room sensor is too coarse, it refuses to answer rather than producing a wrong value.

## v0.6.1 (2026-12-03)

- The bus warning only appears while the bus is actually unverified. The first analysis waits for bus verification.
- Price advice always shows the cheapest and most expensive hours and the price difference. Until the house model is ready, it says that preheating advice is pending.
- The gateway anomaly model no longer flags the hour in progress.
- Swedish status texts in the sensor table, decimal commas in charts, and a removed runtime warning.

## v0.6.0 (2026-12-03)

The app was rewritten from scratch.

- New modular code: collector, store, analytics, models, insights, assistant, web.
- Database schema 2: samples now also hold electricity power and energy, price, heating curve, operating-mode flags, gateway health and humidity. Migration from schema 1 is automatic and first writes a backup.
- Electricity meter, price and humidity are stored even when the heat-pump bus is not verified.
- New models: energy signature, hourly consumption model (Gradient Boosting), grey-box house model (time constant and heat storage), heating curve analysis, defrost baseline per outdoor temperature, gateway anomaly detection (Isolation Forest).
- Electricity price advice from 15-minute prices including fees: whether preheating pays off (heat losses included) and the cheapest time to heat hot water.
- "Today vs expected" consumption comparison.
- New assistant that answers with the installation's own numbers, plus an AI report to copy.
- New tabbed dashboard in local time, with charts and a learning-progress view. Works offline.
- Optional `sensor.thermia_ai_*` entities in Home Assistant.
- The app now starts automatically with Home Assistant.
- Removed the v0.5.0 models that predicted supply temperature. They only reproduced the heat pump's own heating curve.

## v0.5.0 (2026-12-02)

- Experimental local machine learning: Linear Regression, Random Forest, Gradient Boosting and Isolation Forest, trained daily on one CPU thread with chronological validation.

## v0.4.1

- Documentation edition: offline help page in the app. No changes to the database or analytics.

## v0.4.0

- Optional energy observations: solar, house load, battery, grid import, electricity price and PS-LITE context.
- Swedish rule-based assistant and personal 24-hour report.

## v0.3.0

- Digital twin of the XT10 with extra telemetry and TOP-UP status.
- Preliminary heating curve assessment based on the verified curve setting.

## v0.2.0

- Database schema 1 with observations, events and a collection-quality log. Migration with a backup.
- Historical charts and statistics for operating cycles and the compressor.

## v0.1.3: Dashboard Edition (2026-11-30)

- Graphical dashboard with operating status and diagnostic panels.

## v0.1.2

- Bus-progress verification using gateway frame diagnostics.

## v0.1.1

- Raw state, timestamp and rejection diagnostics.

## v0.1.0

- First local HAOS app preview with SQLite history and entity discovery.

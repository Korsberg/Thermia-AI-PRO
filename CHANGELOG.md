# Changelog

These are development milestones. No downloadable releases are published in this repository yet.

## v0.8.0 (2026-12-17)

- **New: electricity forecast for the heat pump** (Energy tab). The hourly outdoor-temperature forecast from the weather entity (`weather.get_forecasts`, read-only, every 30 minutes) is run through the trained hourly Gradient Boosting model.
  - Rest of today, tomorrow (with ± for a whole day, from days the model was not trained on) and tomorrow evening 16–22, with cost when prices are available.
  - Hours with outdoor temperatures outside what the model has seen are marked as less certain.
  - Each day's forecast is logged in `/data/forecast_log.json` (at most 30 days) and compared with the outcome: mean error and whether the forecast tends to be high or low.
  - New finding "Forecast tomorrow", the assistant answers "What is the forecast for tomorrow?", and a new optional sensor `sensor.thermia_ai_prognos_imorgon` (attributes: evening 16–22, cost, uncertainty, hourly values).
- The database is unchanged (schema 2).
- Digital twin: shorter ΔT label at the condenser.

## v0.7.8 (2026-12-17)

- Digital twin: when the compressor frequency is missing, ΔT is marked "compressor unknown" instead of "idle". Before, a missing frequency was read as a stopped compressor.

## v0.7.7 (2026-12-17)

- The digital twin separates confirmed from unknown:
  - Mode lamps have three states: filled = active, dark = off, dashed with ? = unknown (missing signal or bus not verified).
  - ΔT across the radiators is shown as unknown without a verified bus or a value, as frozen when the firmware marks the radiator values as frozen, with ? when their validity is unknown, and marked "(idle)" when the compressor is still. ΔT across the condenser is marked "(idle, no flow)" when the compressor is still.
  - Setback and alarm without a verified bus are shown as last received with a question mark, not as confirmed inactive or no alarm. If the signal is missing they are shown as unknown.
  - The hot-water valve direction is shown as unknown when the signal is missing or the bus is not verified.
- Clarified under the twin: refrigerant circuit, valves, lamps, setback and alarm are display only and not stored; the pump candidates, curve points, heater flags and the setback flag have history in AI PRO.
- Database, bus verification and read-only behaviour are unchanged.

## v0.7.6 (2026-12-17)

- Digital twin aligned with the Pulse V2 card: heating-circuit buffer tank (tank 07D0), weighted hot-water temperature (candidate), hot-water mode, ΔT across the radiators and the condenser, immersion-heater steps 1–3 shown separately (candidates), and mode lamps for compressor, heating, hot water, TOP-UP and defrost.

## v0.7.5 (2026-12-17)

- The digital twin shows more values from gateway firmware V74 (display only, not stored): outdoor-unit ambient sensor, current, running/idle, the outdoor unit's target (candidate), hot gas (discharge pipe), high pressure, refrigerant 1 and 2, expansion valve, compressor temperature and starts today. The four-way valve (candidate) is shown when active.
- The hot-water valve shows whether the condenser water goes to the tank or to the radiators, and the active side is highlighted.
- House side: calendar 4 setback (active and setback temperature), immersion heater (candidate), supply setpoint (candidate), degree minutes, flow switch (candidate) and the active alarm.

## v0.7.4 (2026-12-17)

- `sensor.thermia_ai_sankning_netto` shows a number only when the setback result is reliable: at least 5 setbacks, no suspected model bias, and clearly different from zero. Otherwise it is unknown, and the preliminary figure is in the attribute `preliminart_kwh`.
- Setback duration counts half hours (06:30–11:00 is 4.5 h, not 5 h).
- Cost per setback is calculated only when at least 90 % of the hours have a price. The card shows how many setbacks the cost is based on.
- The physics-check text says "best estimate" instead of "upper limit", because the saving during the setback is also a model estimate.

## v0.7.3 (2026-12-17)

- The setback comparison model uses *room setpoint − outdoor temperature* instead of the two separately. A raised setpoint (20 → 21 °C) is then not an extrapolation. The measured room temperature is deliberately not used, since the setback itself changes it.
- Physics check: after a setback the house has to be reheated, so the rest of the day cannot come out clearly below the comparison. If it does, the result is marked as uncertain.
- Results from fewer than 5 setbacks are shown as preliminary. Cost per month is shown only when the result is clearly different from zero.

## v0.7.2 (2026-12-17)

- History from before the setback flag was stored is labelled per calendar period, walking back from the latest occurrence. A window counts as a setback only if the room actually dropped (≥ 0.25 °C); two misses in a row mark where the schedule began. A newly added period (such as an evening setback) no longer labels old evenings.
- Uncertain windows are excluded from the comparison data for that window and 12 h after, not for the whole day.

## v0.7.1 (2026-12-17)

- **House model no longer approved on weak evidence.** The room sensor controls the heat (room factor), so heat and room temperature depend on each other in normal hours and cannot be separated by the old regression. In v0.7.0 it could show as ready with a time constant of several hundred hours and no skill.
  - The time constant is now measured on hours when space heating is off (free cooling, e.g. during a setback), with an uncertainty range.
  - The cost of storing 1 °C is the energy signature's loss per degree and hour times the time constant.
  - The old regression is used only if it is at least 15 % better than the mean and gives a plausible time constant (20–400 h).
- Preheating advice is shown only with an approved house model.
- **New: setback analysis** for the heat pump's calendar 4 temperature setback. A Gradient Boosting model trained on hours without setback predicts the heating energy the house would have used. Each setback is compared over the following day (until the next setback, at most 24 h): saved during the setback, extra during the rest of the day, and net in kWh and SEK. Uncertainty comes from day-wise cross-validation.
- **New data:** the setback-active flag (06E1) and the setback temperature (03E8) are stored with every sample. Two columns are added automatically; the schema stays at version 2.
- Heating curve analysis and the radiator model skip setback and recovery hours, so the room is no longer compared with 21 °C while the pump is holding 19 °C. A raised setpoint also counts as recovery.
- The radiator model never suggests a lower supply while the room is on average below its setpoint.
- New optional sensor: `sensor.thermia_ai_sankning_netto`.
- The assistant answers "What does the setback save?".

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

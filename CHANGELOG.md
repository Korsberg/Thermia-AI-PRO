# Changelog

These are development milestones. No downloadable releases are published in this repository yet.

## v0.7.21.3 (2026-12-25)

- **AI Self-Check.** The app reads already frozen, resolved outcomes for the *shown* model, separately for the 1-hour and 24-hour forecasts. It compares the latest 7 complete local days with the previous 28. At least 5 of 7 and 14 of 28 days are required, each with at least 12 valid outcomes, plus a qualified day within the last two days. Daily MAE values are weighted equally. The current day, missing outcomes, other model candidates and forecasts issued too late are left out.
- Yellow when MAE has risen by at least 30 % *and* 0.05 kWh/h, on at least 60 % of the current qualified days (at least three). Red when the rise is at least 100 % *and* 0.15 kWh/h, with the same repetition rule. A separate interval check is yellow below 70 % and red below 55 % coverage of the nominal 80 % interval, when at least 48 intervals exist and low coverage recurs.
- Grey when the evidence is insufficient or stale, or the current model is missing. Green means stable against the model's own history, not a proof of absolute forecast quality.
- The card shows MAE, bias, interval hit rate and the evidence used, and separates a deviation from a proven cause. A clear warning appears on Overview, Advice, Forecasts and in the Assistant / AI report. There is no extra retraining beyond the existing six-hour routine, and no automatic model switch or control input.
- Schema 2, model selection, training algorithms, PS-LITE, firmware handling and the v0.7.21.2 backup guard are unchanged. The app still controls nothing.

## v0.7.21.2 (2026-12-25)

- The upgrade snapshot is also taken when the database has observations, quality rows, events or forecasts but no samples. A valid SQLite file is not enough: the Thermia schema and the SHA-256 digest must match the registered copy.
- Before every actual opt-in thinning or aggregation, a fresh, unique, synced, complete snapshot is taken under the write lock. A failure blocks all deletion. DELETE and the minute-to-hour aggregation run in the same transaction. No copy is taken when no rows will be removed, and snapshots are not pruned automatically. `thin_old_data: false` remains the default.
- RC model: sums of squares are guarded against a negative rounding error, and an empty profile is handled. A separate sensitivity test varies a hypothetical temperature-dependent COP multiplier by ±30 %. The statistical 80 % interval is kept; a clearly separate scenario interval is added. Large sensitivity or a search-bound hit marks the model as limited. The same cautious interval is used as RC input for setback assessment. No real COP and no physical-model precision are claimed.
- The 24-hour reference uses the same local clock hour two calendar days before the target. If that hour occurs twice, the latest completed occurrence is used. If the hour is missing, the forecast is omitted. Older frozen forecasts are left unchanged. ML selection is unchanged.
- The installation notes use a private staging directory outside `/config/www`.
- Schema 2 is unchanged. No new control and no firmware change.

## v0.7.21.1 (2026-12-25)

- Thinning and aggregation (`cleanup` and candidate thinning) now require a current, verified backup from this version (`has_verified_backup`). An older event-log marker from v0.7.20 or v0.7.21 is no longer enough.
- On first start the app takes a new checked backup even if the database has already been run with v0.7.21. If the latest marker says the database was new (no samples at upgrade), thinning is allowed only after the later per-cleanup snapshot rules. Otherwise the named file must exist, be a non-empty regular file, open read-only in SQLite and pass `PRAGMA quick_check` with `ok`. If the file is missing, empty, damaged or unreadable, nothing is deleted or aggregated.
- When thinning is requested (`thin_old_data: true`) but the backup cannot be verified, a clear `[WARN]` is written and nothing is removed.
- `cleanup` now counts the rows actually removed in each table. The return value is still the total, with the breakdown available for the log.
- The `forecasts_immutable` trigger now also protects model version (`version`) and training time (`trained_at`). A database from v0.7.21 receives the stricter trigger automatically at start. Existing forecast rows are not rewritten. Outcomes (`actual`, `resolved_at`, `state`) are still filled in as before.
- Schema 2 is unchanged, so v0.7.21 and older can still open the database. The app still controls nothing. `thin_old_data` remains `false` by default.

## v0.7.21 (2026-12-24)

- **History is kept by default.** Thinning is off. No samples, minute values, battery values or quality rows are deleted or aggregated automatically. New option `thin_old_data` (default `false`). With `true`, the v0.7.20 limits apply: samples 400 days, other measurements 365 days, battery values 90 days, quality log 120 days, and hourly values for candidate signals after 14 days.
- Before first start a checked backup is taken. If it fails, forecast history does not start. A clock jump backwards can no longer overwrite stored history.
- **Untouched final test.** The last 20 % of hours no longer affect which model is chosen, whether it is used, or the interval width. "Today vs expected" is judged by a model that was not trained on today's hours.
- **Immutable forecast log.** Forecasts for the next hour and for 24 hours ahead are stored in a new `forecasts` table *before* the outcome, cannot be changed afterwards, and are compared automatically. MAE, bias, MAPE and interval hit rate are followed over time. A verdict of ML against Ridge, the rule of thumb and persistence requires at least 28 days and a 99 % interval. Otherwise the page says there is too little history.
- **House cross-check.** The RC model, free cooling and the energy signature are compared with intervals: compatible, contradictory, or too uncertain. The RC model is marked limited when the time constant is estimated above 250 h, because the interval then proved too narrow in tests.
- **PS-LITE, read-only.** The profitability formula and the price sensors are recomputed from the supplied draft, and the app shows whether the installed sensors agree. Hourly import cap, solar, measured battery efficiency and the heat-pump electricity price are split into Measured, Calculated and Hypothesis.
- New **Forecasts** tab with charts. The model card shows why a model was chosen or rejected. Advice is marked as a hypothesis until it is verified. The Health tab shows storage size.
- Analysis and training run at lower priority so collection and the dashboard stay responsive. numpy, scipy, scikit-learn, joblib, threadpoolctl and cloudpickle are pinned in the image.
- Schema 2 is unchanged apart from the new `forecasts` table, added after a backup. The app still controls nothing and makes no new Home Assistant writes.

## v0.7.20 (2026-12-24)

- **Multi-model comparison.** At every retrain (every six hours) the app compares a rule of thumb, Ridge, Gradient Boosting, Random Forest and Extra Trees with 4-fold chronological validation and a final test on the last 20 %. In this version the final test still took part in model selection; v0.7.21 made that test independent.
- The simplest adequate model is used: a more advanced model is chosen only when its error is more than 5 % lower both in cross-validation (at least 3 of 4 blocks) and in the selection test. A model is used only if it beats both the rule of thumb and a simple mean by at least 3 %, in at least 3 of 4 blocks and in the selection test.
- An 80 % interval is shown on the forecast, from real forecast errors. Models older than 48 h, malformed or implausible fall back to the rule of thumb. The app still starts without scikit-learn.
- New tabs and analyses: **Curve** (verification of CURVE +5, 0 and −5, comfort guard, room-sensor influence, lowest observed compressor duty, scatter plot); **House** RC model with uncertainty (never narrower than ±15 %, wider when days are noisy); cooling, safe setback and preheating; **Maintenance** against the installation's own 28-day reference (heat per day, compressor power, ΔT, defrost, hot water). Circulation pumps stay unverified candidates.
- Night charging is checked against the prices at decision time. Car and battery context, cost with quarter-hour prices, and model cost are shown. Data quality, gateway health per day, and a split into Fact, Hypothesis and Verified conclusion.
- Fixes: the setback model is validated in contiguous day blocks; the house regression chooses window length on its own non-overlapping block; curve-analysis uncertainty accounts for days hanging together; the anomaly model judges only hours it was not trained on; the radiator model gives no suggestion when the after-test is poor. Minute values for candidate signals were aggregated to hourly values after 14 days (this automatic thinning was turned off in v0.7.21). Energy during gaps longer than 2 hours is counted, spread evenly and marked as estimated. Implausible values, spikes and false counter readings are cleaned in the analysis, not in the database.
- Schema 2 is unchanged. A backup is taken before first start. The app still controls nothing.

## v0.7.19.1 (2026-12-24)

- Days without an energy measurement are shown as "–" instead of 0 kWh / 0 SEK. The report shows measured hours and the setpoint per day.
- The energy signature and follow-up scale partly measured days to 24 h without counting gap energy twice.
- The hourly model is validated chronologically in three steps and used only if it beats the rule of thumb. An old model is removed if retraining fails.
- Learning bars show quality when there is enough data but the model is not approved.
- Battery: PS-LITE's stored decision and the app's worked example are kept apart; a contradiction is stated.
- Grid import: missing hours are explained, and the meter difference including gaps is shown.
- The anomaly model warns only after at least 3 marked hours. Dropped frames are counted correctly after a restart.
- Smaller fixes: compressor starts over 24 h, defrost comparison, the pump check's "today", setbacks with missing hours, charges per day, price lists without a time zone, negative bars.
- An energy counter that stands still for at least an hour while the power sensor shows consumption is counted from power. Impossible values (for example 0 °C indoors or in the tank) are stored as unknown.
- The web server answers only Home Assistant ingress.
- Schema 2 is unchanged. The app controls nothing.

## v0.7.19 (2026-12-23)

- Grid cost: an interval that starts exactly at a quarter-hour price change still uses the new price, but is now marked as estimated. Two readings cannot show exactly when the price sensor updated. Intervals that end exactly at the change still use the previous price, without an estimate.
- The cost card states that grid cost is not exact and is not a basis for savings assessments.

## v0.7.18 (2026-12-23)

- Fixes after review of v0.7.17 (which was not installed). Grid cost: an interval that ends exactly at a quarter-hour change uses the previous price; one that starts exactly at the change uses the new price (v0.7.19 later marked the latter as estimated). Only intervals with the change inside are split by time and marked estimated.
- The time split assumes even consumption over 5 minutes. Pump start/stop or meter resolution can make the amount slightly wrong, so that part is reported separately.
- Preheating: the "too uncertain" text is shown only when uncertainty is what stops the model. If the time constant is implausible (outside 15–800 h), that reason is shown.

## v0.7.17 (2026-12-23)

- Curve advice: "wait until the setback test has a reliable result" is replaced with "keep collecting comparable days and evaluate again". The curve suggestion is shown as a hypothesis while the setback is followed.
- Grid cost: intervals that contain a quarter-hour price change now use the price before and after, with energy split by time. That part is reported separately as estimated. Intervals that cannot be split (more than one possible change) are shown as price changes as before.
- Preheating and the house model: when measuring time is enough but the time constant is still too uncertain, the text now says so, with the needed ±35 % limit.
- The marker for two app readings and the internal tracking event are hidden in the interface and the assistant. They remain in the database so follow-up still works.
- No new entities. Schema 2 is unchanged. The app controls nothing.

## v0.7.16

- Hot-water blocking is not suggested when the time between charges is unknown. An estimated interval is not a guarantee of comfort or future hot-water need.
- Curve advice says wait when analyses or curve points point in opposite directions. A missing room analysis, room deviation or comparable points gives no change advice. Older incompatible suggestions in other views point to Advice.
- Every curve point and setting needs two consecutive valid app readings, without a gap or bus outage, before a change is logged. This does not prove two separate updates from the pump. Follow-up uses only new marked events after this version. Earlier events and other history are kept.
- The cost picture shows missing evidence as unknown and states coverage of energy and prices. Price scenarios are kept apart from actual grid purchase and do not include the battery's real cost.
- Setback and assistant texts mark model estimates and do not claim a certain saving when uncertainty is missing. A lower outcome after a setback is no longer described as physically impossible.
- Bus verification, schema 2 and pump control are unchanged. Optional publishing of the app's own sensors works as before.

## v0.7.15 (2026-12-23)

- New **Advice** tab with one Recommendations card. Each piece of advice shows the action, why, an estimate in SEK per month with an interval, certainty, comfort impact and how the app will follow it up. Evidence is marked Measured, Model or Assumption. When data are too weak the card says "No advice yet".
  - Heating curve: the radiator model and the room analysis are weighed into one piece of advice. If they disagree, the advice is wait.
  - Hot water – times: a concrete blocking window for calendar 1 from 14 days of hourly prices, when charges start and how long the tank lasts. The gain is counted against the hours immediately after the block, not against the day's average. Overlap with PS-LITE's no-import window is mentioned.
  - Hot water – stop temperature: starts from the set stop. A suggestion only from 55 °C.
  - Temperature setback and preheating: no advice while the effect is smaller than the uncertainty.
- **Before/after follow-up**: changes to CURVE points, the room setpoint and hot-water start/stop are logged. A new setting must be read twice in a row before it is logged. The app compares 10 days before and after: heating against the energy signature (weather-normalised), hot water in kWh per day, room deviation, and starts or charges. The result is "too early" (fewer than 4 complete days), "no reliable difference" or a measured change with ±. A large weather difference and several nearby changes are marked.
- **Cost picture** for the last 7 complete days: bought from the grid, battery charge and delivery (with measured time), heat-pump kWh and SEK, of which heating and hot water. The setback's model estimate is shown separately with ±.
- **Pump health** at the top of the Health tab: radiator ΔT in stable heating by outdoor-temperature band, compressor starts and defrosts at similar outdoor temperature, and short runs — compared with the installation's own earlier operation. Candidate signals are not used.
- The assistant weights topic words instead of taking the first hit. New topics: recommendations, follow-up, cost, battery and PS-LITE, pump health. Questions without data, or without a match, get an honest "cannot answer".
- Three new optional sensors: `sensor.thermia_ai_rekommendation`, `sensor.thermia_ai_kurvrad`, `sensor.thermia_ai_varmvattenrad`.
- Still read-only. Schema 2 is unchanged.

## v0.7.14 (2026-12-21)

- Battery & heat uses the same battery-level sensor as collection on the Energy tab. Both tabs now show the same value, and 0 % means the battery is at its lowest allowed level. The entity can be changed in `cooperation_entities.soc`.

## v0.7.13 (2026-12-21)

- Battery & heat: the profitability decision is shown with the time it was taken. The time comes from when the decision automation last ran; the select entity's own change time is not used, because it stays still when the same decision is chosen again. The automation entity can be changed in configuration.
- Grid-import cost separates price changes from gaps: intervals where the price changes at a quarter-hour are shown as price changes not included; missing data as gaps.

## v0.7.12 (2026-12-21)

- The empty-battery notice during no-import is checked against the import meter: measured import, no increase on the meter, or "grid purchase may occur" when the points are not enough. A low battery level is not in itself treated as grid purchase.

## v0.7.11 (2026-12-21)

- Battery and PS-LITE values are stored every five minutes instead of every minute. Live values on the tab still update every minute. Totals now allow up to 15 minutes between two points.
- Battery and PS-LITE rows were then cleaned after 90 days (other observations after 365 days). From v0.7.21 that automatic thinning is off unless `thin_old_data` is enabled.
- The Battery & heat tab uses Swedish number format. A new notice appears when no-import is active but the battery is almost empty (at most 5 %). Grid purchase is checked against the import meter during no-import over the last 30 minutes (at least 10 minutes of continuous measurement).
- Schema 2 is unchanged.

## v0.7.10

- First Battery & heat tab: PS-LITE night span, charge window, no-import and stored decision, plus battery level and power.
- Collects the battery energy counters and grid import in the existing observations from the installation day. Only continuous intervals are summed, and coverage is reported. Schema 2 is unchanged.
- Shows approximate cost of measured grid import in intervals with a known unchanged price. Also shows price comparisons as scenarios and the existing setback analysis. No calculation of actual battery gain or of the setback's combined effect was added.
- No changes to control or pump communication.
- The car's reported connection, charging mode and power are shown separately, with unknown or conflicting state where needed. Car energy and cost are not calculated.

## v0.7.9 (2026-12-18)

- The house model measures cooling on minute data: every stop in heating of at least 40 minutes counts (the first 20 minutes after the stop are skipped because the radiators still give off heat). Before, whole hours with almost no heating were required, which gave zero hours on the development installation even though the heat pump stood still for several hours during the evening setback. The accepted time constant is raised to 800 h (from 400 h), as the house is heavy.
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

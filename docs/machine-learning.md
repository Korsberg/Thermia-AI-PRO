# AI and machine learning in Thermia AI PRO

This page describes what v0.7.21.3 implements. Everything runs locally on the Home Assistant host. No cloud service and no language model are used. The app is read-only: it never controls the heat pump and never changes ESP32, RS485, DCM, PS-LITE or Home Assistant automations.

## Pipeline

Home Assistant states → validation and bus verification → SQLite (one row per minute) → hourly and daily aggregation → models → findings, advice, forecasts and assistant answers.

Heat-pump values are stored only while communication is verified: Bus OK must be on, the gateway frame counter must keep increasing, and the last frame must be under 10 s old. Missing values are never treated as zero. Supply and return temperatures are stored only during pure space heating. Impossible values, single-sample spikes and false counter readings are set to unknown in the analysis; the stored rows are not rewritten.

## Aggregation

- **Energy per sample** is the increase of the electricity meter's kWh counter between consecutive samples. Power × time is used where the counter is missing, and implausible jumps are discarded. If the counter stands still for at least an hour while the power sensor shows consumption, energy is counted from power.
- **Hourly values** are coverage-weighted means and sums. Hours with poor coverage are excluded from the models.
- **Hot-water energy** is the energy used while the operating mode is hot water. Heating energy is the rest.
- **Cycles** (compressor, defrost, hot water) are counted only when both their start and their end were observed.
- **Gaps.** Energy during a collection gap is spread evenly. Gaps longer than 2 hours are marked as estimated; the price is then unknown and that energy is left out of the cost.

## Models

| Model | Method | What it learns | Needs |
| --- | --- | --- | --- |
| Energy signature | Robust linear regression on daily values | kWh per day against outdoor temperature; flags deviating days | 7 full days, 3 °C spread |
| Hourly consumption | Rule of thumb, Ridge, Gradient Boosting, Random Forest, Extra Trees | kWh per hour from outdoor temperature, the 6-hour outdoor average, time of day and setpoint | 168 complete hours |
| House model | Free-cooling regression + energy signature; RC model as a hypothesis | Time constant (with range), cooling rate, kWh per stored °C | 30 hours in at least 5 stops of 40 min or more |
| Setback analysis | Counterfactual Gradient Boosting | Net kWh and SEK per calendar-4 setback, with uncertainty | 120 hours without setback |
| Heating curve | Regression of daily room deviation against outdoor temperature | Whether the curve is too flat or too steep, or offset | 10 days, 5 °C spread |
| Defrost baseline | Rates per outdoor-temperature band | Normal defrosts per day; flags at least double the normal rate | 12 h per band |
| Gateway anomalies | Isolation Forest | Unusual hours of bus coverage, dropped frames, heap and frame age | 168 hours |
| Maintenance | Comparison with the installation's own first 28 complete days | Slow change in heat, compressor power, ΔT, defrost and hot water | 28-day reference, then 14 recent days |

### Hourly model selection

From v0.7.20 the app compares five candidates at every retrain:

1. Rule of thumb: mean kWh per 2 °C outdoor band.
2. Ridge (linear regression).
3. Gradient Boosting.
4. Random Forest.
5. Extra Trees.

Validation is chronological: a later hour is never used to predict an earlier one. The hours are split into selection data (the oldest 80 %) and a final test (the newest 20 %). Inside the selection data, 4-fold rolling-origin validation is used.

The simplest adequate model is kept. Ridge is used unless a tree model is more than 5 % better both in the folds (and wins at least 3 of 4) and on the selection block. A second tree model must beat the first in the same way. A model is used only if it beats both the rule of thumb and a simple mean by at least 3 %, in at least 3 of 4 folds and on the selection block. Otherwise the rule of thumb is shown.

In v0.7.20 the final 20 % still took part in that choice. From v0.7.21 the final test is untouched: it does not choose the model, decide whether the model is used, or set the interval width. It is reported once, after the choice. The model that then runs is refitted on all hours. "Today vs expected" is judged by a model that was not trained on today's hours.

An 80 % interval is taken from real out-of-sample errors. A model older than 48 hours, malformed or implausible falls back to the rule of thumb. The app still starts if scikit-learn is missing; then only the rule of thumb and Ridge are compared.

### House model

The heat pump's room factor makes the heat follow the room sensor. In normal hours, heat input and room temperature therefore depend on each other (a closed loop), and a regression of room change on outdoor difference and heat cannot separate the two. In v0.7.0 this regression could be approved with a time constant of several hundred hours and no predictive skill. From v0.7.1:

1. **Time constant from free cooling.** Stops in the minute data where the compressor does not heat (no space heating, hot water or defrost) and that last at least 40 minutes are used. The first 20 minutes after each stop are skipped, since the radiators still give off heat. Each stop gives the room's cooling rate (least squares over the stop) and the mean outdoor − room difference, weighted by its length. The stops are fitted to

   dT_room/dt = (T_out − T_room) / τ + g

   where `g` is free heat. If the spread in T_out − T_room is too small to separate `g`, the fit goes through the origin, which makes τ somewhat long. A bootstrap gives the uncertainty. The model is approved when τ is 15–800 h, there are at least 30 hours in at least 5 stops, and the relative uncertainty is below 35 %.
2. **Storage cost from the energy signature.** In steady state the house loses −k/24 kWh of electricity per hour and °C (k from the energy signature), so storing 1 °C costs (−k/24) · τ kWh.
3. **Old regression as fallback.** ΔT_room = a · Σ(T_out − T_room) · Δt + b · E_heat + c on 3- and 6-hour windows is used only if it is at least 15 % better than the mean on held-out data and gives a plausible time constant. Window length is chosen on its own non-overlapping block.

In a simulated house with a true time constant of 100 h, free cooling gave 104 h (range 88–126 h). If space heating never stops completely (a mild setback, as on the development installation), the house model stays unapproved and preheating advice is not shown.

From v0.7.20 a physics-based RC model is also fitted:

C · dT_room/dt = (T_out − T_room) / R + η · P_el + q_free

Electric power is only a proxy for heat, because there is no heat meter, no flow meter and no sun data. The statistical interval is never narrower than ±15 % and is wider when days are noisy. Status "limited" means the evidence is not enough. From v0.7.21 the RC model is marked limited when τ is estimated above 250 h. From v0.7.21.2 a separate sensitivity test scales a hypothetical temperature-dependent COP multiplier by ±30 %. That scenario interval is not the statistical 80 % interval and is not a measured COP. Large sensitivity, or a scenario that hits the search bound, marks the model as limited.

From v0.7.21 the three views are cross-checked: τ from free cooling against the RC model, and heat loss (kWh of electricity per hour and °C) from the energy signature against the RC model. Overlapping 80 % intervals mean the methods do not contradict each other, not that the value is proven. All figures are electricity, not delivered heat.

### Setback analysis

The heat pump's calendar 4 lowers the room setpoint to a shared setback temperature (03E8) in date and weekday periods.

- **Labelling.** Each hour is labelled normal, setback or recovery. The active flag (06E1) is stored from v0.7.1 and used where available. Older history is labelled from the weekday periods, walking back from the latest occurrence: a window counts only if the room dropped ≥ 0.25 °C, and two misses in a row mark where the schedule began. Recovery lasts until the room is back near its level before the setback or near the setpoint (at most 12 h). A raised setpoint also starts a recovery.
- **Counterfactual.** A Gradient Boosting model is trained on normal hours outside any setback window. Its inputs are room setpoint − outdoor temperature, setpoint − the 6-hour outdoor average, and time of day. The measured room temperature is deliberately not an input, since the setback changes it. Using the difference rather than the setpoint itself keeps a changed setpoint (20 → 21 °C) inside the range the model has seen.
- **Per setback.** The window runs from the start of the setback to the next setback, at most 24 h, so slow recovery in a heavy house is included. Saved = expected − actual during the setback; extra = actual − expected for the rest of the window; net = saved − extra. Hot water is excluded. SEK is calculated with the hourly price that applied, only when at least 90 % of the hours have a price.
- **Uncertainty.** Cross-validation by whole days, and from v0.7.20 by contiguous day blocks, gives the error of a 24-hour sum. The model error is shared by all setbacks, so the interval is ±2 · sd · √(1/setbacks + 1/training days). In placebo tests (setback labels on a simulation without any setback) the interval covered zero in 8 of 8 runs.
- **Checks.** Fewer than 5 setbacks: preliminary. If the rest of the day comes out clearly below the comparison, the result is marked uncertain. From v0.7.16 a lower outcome after a setback is not described as physically impossible. The optional sensor `sensor.thermia_ai_sankning_netto` shows a number only when the result is reliable. Advice stays a hypothesis until the effect is larger than the uncertainty.

### Forecasts against reality

From v0.7.21, before an hour starts, the app stores what the shown model, the best tree model, Ridge, the rule of thumb and persistence (the same clock position last time) predict, for the next hour and for 24 hours ahead. The row cannot be changed afterwards. When the hour has ended, the measured electricity is filled in. Only the outcome fields are written later. From v0.7.21.1 the immutable trigger also protects model version and training time.

No weather forecast is used. For the next hour the outdoor temperature is the latest measured hour. For 24 hours ahead, from v0.7.21.2, the reference is the same local clock hour two calendar days before the target. If that hour occurs twice (autumn clock change), the latest completed occurrence is used. If the hour is missing (spring clock change), the forecast is omitted. Older frozen forecasts are left unchanged.

MAE, bias, MAPE and the 80 % interval hit rate are followed over time. A verdict that ML is better than Ridge, the rule of thumb and persistence requires at least 28 days with at least 12 comparable hours, a 99 % interval for the difference, and at least 3 % lower error. Otherwise the page says there is too little history. "ML is better" is said only when that holds against all three references.

### AI Self-Check

From v0.7.21.3 the app reads already frozen, resolved outcomes for the shown model, separately for 1 hour and 24 hours. It compares the latest 7 complete local days with the previous 28. At least 5 of 7 and 14 of 28 days are required, each with at least 12 valid outcomes, plus a qualified day within the last two days. Daily MAE values are weighted equally. The current day, missing outcomes, other candidates and forecasts issued too late are left out.

- **Grey:** collecting evidence, or the current forecast cannot be judged.
- **Green:** no repeated worsening against the thresholds. This is not a guarantee of absolute accuracy.
- **Yellow:** MAE higher by at least 30 % *and* 0.05 kWh/h, on at least 60 % of the current qualified days (at least three).
- **Red:** MAE higher by at least 100 % *and* 0.15 kWh/h, with the same repetition rule.
- **Interval coverage**, checked separately: yellow below 70 %, red below 55 % of a nominal 80 % interval, when at least 48 intervals exist, at least four days have at least 12 intervals, and at least three days show the same worsening. Missing intervals are unknown, not misses.

These are transparent review limits, not a statistical proof of model failure. Weather, operation and the mix of algorithms can change in the same period. Bias and a change of the most common algorithm are observation traces, not a proven cause. A rolling reference can also adapt to a long-lasting error. An uncertain forecast must not be the only basis for advice. The check does not retrain, switch models or control the heat pump. The existing six-hour training is unchanged.

The status is shown on Overview, Advice and Forecasts. The assistant answers questions about the self-check, and the AI report includes the same assessment.

### Model status

Each model reports two separate things: whether it has enough data, and whether its result is approved. A model with enough data is still rejected if its parameters are implausible, for example a negative or unrealistically long time constant. Findings are also split into Fact (measured), Hypothesis (model or unverified signal) and Verified conclusion (passed a stated test).

### Validation

The hourly model is fitted and chosen on the oldest 80 % of the data. From v0.7.21 the newest 20 % is an independent final test. The house model's free-cooling fit is approved only with enough stops and a plausible time constant. The anomaly model judges only hours it was not trained on.

## Radiator model and local curve adjustments

The model uses normal hours (no setback or recovery) with at least 20 minutes of space heating in which the room temperature is stable (within 0.2 °C from the hour before to the hour after). In those hours the radiators give off what the house loses:

duty · (T_mean − T_room)^1.3 = c · (T_room − T_out) − g

- `duty` is the share of the hour in space-heating mode.
- `T_mean` is the mean of supply and return.
- `c` is the ratio of the house's heat loss to the radiator constant.
- `g` is free heat, such as sun and people.

The supply–return difference is modelled as proportional to the radiator output.

Solving for duty = 1 gives the supply temperature needed to hold the room sensor's setpoint at each outdoor temperature. At +5, 0 and −5 °C this is compared with the median supply the pump delivered in stable hours, which needs at least 6 hours within ±2.5 °C of that point. The difference is the suggested change to CURVE +5, 0 or −5, rounded and limited to ±5 °C, and only shown when it is at least 1.5 °C. From v0.6.5 a suggestion is at most ±2 °C per step. No lower supply is suggested while the room is on average below its setpoint. From v0.7.20 no suggestion is given when the after-test is poor. CURVE and the setpoint are not changed. Rows outside the observed outdoor range are labelled as calculated. The Curve tab shows measured hours, calculated need, what the pump delivered and any suggestion, with a comfort guard. In the development test with a simulated house, the model reproduced the known supply need at 0 °C to within 1 °C.

## Advice, follow-up, usage vs price, hot water and room temperature

- **Advice** (from v0.7.15): each recommendation states action, reason, SEK per month with an interval, certainty, comfort impact and follow-up. Evidence is marked Measured, Model or Assumption. Weak data gives no advice. Curve advice waits when the radiator model and the room analysis disagree.
- **Follow-up**: a curve point, room setpoint or hot-water start/stop must be read twice in a row, without a gap or bus outage, before the change is logged. Two readings can still be the same cached Home Assistant value. The app compares 10 days before and after, weather-normalised through the energy signature.
- **Usage vs price**: each hour's heating and hot-water kWh is valued at the price that applied. It is compared with the day's average price and with the most expensive quarter of that day's hours. This is a valuation, not the amount paid when battery or solar supplies the load.
- **Hot-water start/stop**: the tank temperature just before each full charge and the highest value during it, on whichever tank sensor (top or middle) changes most. Observed temperatures are not necessarily the pump's set limits.
- **Room temperature and cost**: the energy signature's kWh per degree applies equally to a change indoors. It is valued at the average price paid for heating.
- **Battery & heat**: PS-LITE values are read only. From v0.7.21 the profitability formula and price sensors are recomputed from the supplied draft and compared with the installed sensors. The app never writes to the battery, calendar or pump.

## Price advice

The app reads a price list with 15-minute slots, including fees, and averages it per hour. It looks for the most expensive 3-hour block in the next 24 hours and the cheapest 3-hour block in the 12 hours before it.

With an approved house model, the app estimates the gain from preheating by +0.5 °C:

- energy stored: 0.5 / b kWh
- share kept until the expensive block: exp(−a · gap)
- gain: the stored heat that is kept, valued at the expensive price, minus everything stored, valued at the cheap price

Hot-water advice compares the measured kWh per charge at the cheapest 2-hour block with the cost at the most expensive block. Grid-cost intervals that contain a quarter-hour price change are split by time and marked as estimated.

## Limits

- No flow meter, so neither delivered heat nor COP is measured. The house model works in electrical kWh. The RC ±30 % COP figures are a hypothetical scenario, not a measurement.
- Solar gains, other heat sources, airing and occupancy are not modelled. They appear as noise and lower the R².
- No weather forecast is used.
- Advice is advisory. The app never changes heat-pump settings.
- AI Self-Check green is stability against the model's own history, not proof that a forecast is good enough to act on alone.

## Persistence

- Samples: `/data/thermia.sqlite3`, schema 2. From v0.7.21 raw minute history is kept. `thin_old_data` is `false` by default.
- With `thin_old_data: true`, the v0.7.20 limits apply: samples 400 days, other measurements 365 days, battery values 90 days, quality log 120 days, and hourly values for candidate signals after 14 days. Thinning cannot be undone without a backup.
- From v0.7.21.1 thinning requires a verified upgrade backup (`has_verified_backup`). From v0.7.21.2 a fresh, unique, complete snapshot is taken under the write lock before every actual delete, and DELETE plus minute-to-hour aggregation run in one transaction. Snapshots are not pruned automatically.
- Forecasts: table `forecasts`, about 10 rows per hour. Stored forecasts cannot be rewritten.
- Trained models: `/data/thermia_models_v2.joblib`, retrained every six hours, at lower priority than collection and the dashboard.
- numpy, scipy, scikit-learn, joblib, threadpoolctl and cloudpickle are pinned so a rebuild cannot silently change results.
- The database and models are included in Home Assistant backups of the app. Rollback is that backup. Stop the app first. Do not restore only the database file while the app is running. Avoid rolling back to v0.7.20 or earlier, which thin history automatically.

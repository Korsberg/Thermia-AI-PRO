# AI and machine learning in Thermia AI PRO

This page describes what v0.8.0 implements. Everything runs locally on the Home Assistant host. No cloud service and no language model are used.

## Pipeline

Home Assistant states → validation and bus verification → SQLite (one row per minute) → hourly and daily aggregation → models → findings, advice and assistant answers.

Heat-pump values are stored only while communication is verified: Bus OK must be on, the gateway frame counter must keep increasing, and the last frame must be under 10 s old. Missing values are never treated as zero. Supply and return temperatures are stored only during pure space heating.

## Aggregation

- **Energy per sample** is the increase of the electricity meter's kWh counter between consecutive samples. Power × time is used where the counter is missing, and implausible jumps are discarded.
- **Hourly values** are coverage-weighted means and sums. Hours with poor coverage are excluded from the models.
- **Hot-water energy** is the energy used while the operating mode is hot water. Heating energy is the rest.
- **Cycles** (compressor, defrost, hot water) are counted only when both their start and their end were observed.

## Models

| Model | Method | What it learns | Needs |
| --- | --- | --- | --- |
| Energy signature | Robust linear regression on daily values | kWh per day against outdoor temperature; flags deviating days | 7 full days, 3 °C spread |
| Hourly consumption | Gradient Boosting (scikit-learn) | kWh per hour from outdoor temperature, the 6-hour outdoor average, time of day and setpoint | 168 complete hours |
| House model | Free-cooling regression + energy signature | Time constant (with range), cooling rate, kWh per stored °C | 30 hours without space heating |
| Forecast | Hourly Gradient Boosting on the weather forecast | Expected kWh per hour for 36 h, tomorrow and tomorrow evening, with uncertainty | Trained hourly model and an hourly weather forecast |
| Setback analysis | Counterfactual Gradient Boosting | Net kWh and SEK per calendar-4 setback, with uncertainty | 120 hours without setback |
| Heating curve | Regression of daily room deviation against outdoor temperature | Whether the curve is too flat or too steep, or offset | 10 days, 5 °C spread |
| Defrost baseline | Rates per outdoor-temperature band | Normal defrosts per day; flags at least double the normal rate | 12 h per band |
| Gateway anomalies | Isolation Forest | Unusual hours of bus coverage, dropped frames, heap and frame age | 168 hours |

### House model

The heat pump's room factor makes the heat follow the room sensor. In normal hours, heat input and room temperature therefore depend on each other (a closed loop), and a regression of room change on outdoor difference and heat cannot separate the two. In v0.7.0 this regression could be approved with a time constant of several hundred hours and no predictive skill. From v0.7.1:

1. **Time constant from free cooling.** Hour pairs where space heating is off (and was almost off the hour before, so radiator after-heat is excluded) are fitted to

   dT_room/dt = (T_out − T_room) / τ + g

   where `g` is free heat. If the spread in T_out − T_room is too small to separate `g`, the fit goes through the origin, which makes τ somewhat long. A bootstrap gives the uncertainty. The model is approved when τ is 15–400 h and the relative uncertainty is below 35 %.
2. **Storage cost from the energy signature.** In steady state the house loses −k/24 kWh of electricity per hour and °C (k from the energy signature), so storing 1 °C costs (−k/24) · τ kWh.
3. **Old regression as fallback.** ΔT_room = a · Σ(T_out − T_room) · Δt + b · E_heat + c on 3- and 6-hour windows is used only if it is at least 15 % better than the mean on held-out data and gives a plausible time constant.

In a simulated house with a true time constant of 100 h, free cooling gave 104 h (range 88–126 h). If space heating never stops completely (a mild setback, as on the development installation), the house model stays unapproved and preheating advice is not shown.

### Forecast

The hourly energy model (Gradient Boosting on outdoor temperature, the previous 6-hour outdoor mean, time of day and setpoint) is also used forward in time. Every 30 minutes the app asks the weather entity for its hourly forecast with `weather.get_forecasts`; the call only reads. For the next 36 hours the forecast temperature replaces the measured one, and the 6-hour mean is built from measured hours first and forecast hours after.

- **Output:** kWh per hour, summed for the rest of today, tomorrow and tomorrow evening 16–22 (the window when the home battery covers the house), with cost from the hourly prices.
- **Uncertainty:** the model's error on whole 24-hour blocks of held-out data (RMSE), shown as ±2 · RMSE for a day.
- **Range check:** hours with a forecast temperature more than 1 °C outside the range seen in training are marked.
- **Follow-up:** the latest forecast for each day made before the day starts is logged and compared with the measured consumption (scaled to 24 h), giving mean error and bias over the last 14 days.
- **Limits:** hot water and setbacks are included only as the average pattern in the training data. Weather-forecast errors are not included in the ±.

### Setback analysis

The heat pump's calendar 4 lowers the room setpoint to a shared setback temperature (03E8) in date and weekday periods.

- **Labelling.** Each hour is labelled normal, setback or recovery. The active flag (06E1) is stored from v0.7.1 and used where available. Older history is labelled from the weekday periods, walking back from the latest occurrence: a window counts only if the room dropped ≥ 0.25 °C, and two misses in a row mark where the schedule began. Recovery lasts until the room is back near its level before the setback or near the setpoint (at most 12 h). A raised setpoint also starts a recovery.
- **Counterfactual.** A Gradient Boosting model is trained on normal hours outside any setback window. Its inputs are room setpoint − outdoor temperature, setpoint − the 6-hour outdoor average, and time of day. The measured room temperature is deliberately not an input, since the setback changes it. Using the difference rather than the setpoint itself keeps a changed setpoint (20 → 21 °C) inside the range the model has seen.
- **Per setback.** The window runs from the start of the setback to the next setback, at most 24 h, so slow recovery in a heavy house is included. Saved = expected − actual during the setback; extra = actual − expected for the rest of the window; net = saved − extra. Hot water is excluded. SEK is calculated with the hourly price that applied, only when at least 90 % of the hours have a price.
- **Uncertainty.** 4-fold cross-validation by whole days gives the error of a 24-hour sum. The model error is shared by all setbacks, so the interval is ±2 · sd · √(1/setbacks + 1/training days). In placebo tests (setback labels on a simulation without any setback) the interval covered zero in 8 of 8 runs.
- **Checks.** Fewer than 5 setbacks: preliminary. If the rest of the day comes out clearly below the comparison, the result is marked uncertain, since recovery cannot save heat. The optional sensor `sensor.thermia_ai_sankning_netto` shows a number only when the result is reliable.

### Model status

Each model reports two separate things: whether it has enough data, and whether its result is approved. A model with enough data is still rejected if its parameters are implausible, for example a negative or unrealistically long time constant. The house model is the most sensitive; see above for why it is measured on free cooling only.

### Validation

The hourly model and the house model are fitted on the oldest 80 % of the data and evaluated on the newest 20 %. Their error is compared with a simple baseline: the mean kWh per 2 °C outdoor band for the hourly model, and the mean temperature change for the house model. Only after that are they refitted on all the data.

## Radiator model and local curve adjustments

The model uses normal hours (no setback or recovery) with at least 20 minutes of space heating in which the room temperature is stable (within 0.2 °C from the hour before to the hour after). In those hours the radiators give off what the house loses:

duty · (T_mean − T_room)^1.3 = c · (T_room − T_out) − g

- `duty` is the share of the hour in space-heating mode.
- `T_mean` is the mean of supply and return.
- `c` is the ratio of the house's heat loss to the radiator constant.
- `g` is free heat, such as sun and people.

The supply–return difference is modelled as proportional to the radiator output.

Solving for duty = 1 gives the supply temperature needed to hold the room sensor's setpoint at each outdoor temperature. At +5, 0 and −5 °C this is compared with the median supply the pump delivered in stable hours, which needs at least 6 hours within ±2.5 °C of that point. The difference is the suggested change to CURVE +5, 0 or −5, rounded and limited to ±5 °C, and only shown when it is at least 1.5 °C. No lower supply is suggested while the room is on average below its setpoint. CURVE and the setpoint are not changed. Rows outside the observed outdoor range are labelled as calculated. In the development test with a simulated house, the model reproduced the known supply need at 0 °C to within 1 °C.

## Usage vs price, hot water and room temperature

- **Usage vs price**: each hour's heating and hot-water kWh is valued at the price that applied. It is compared with the day's average price and with the most expensive quarter of that day's hours.
- **Hot-water start/stop**: the tank temperature just before each full charge and the highest value during it, on whichever tank sensor (top or middle) changes most.
- **Room temperature and cost**: the energy signature's kWh per degree applies equally to a change indoors. It is valued at the average price paid for heating.

## Price advice

The app reads a price list with 15-minute slots, including fees, and averages it per hour. It looks for the most expensive 3-hour block in the next 24 hours and the cheapest 3-hour block in the 12 hours before it.

With an approved house model, the app estimates the gain from preheating by +0.5 °C:

- energy stored: 0.5 / b kWh
- share kept until the expensive block: exp(−a · gap)
- gain: the stored heat that is kept, valued at the expensive price, minus everything stored, valued at the cheap price

Hot-water advice compares the measured kWh per charge at the cheapest 2-hour block with the cost at the most expensive block.

## Limits

- No flow meter, so neither delivered heat nor COP is measured. The house model works in electrical kWh.
- Solar gains, other heat sources, airing and occupancy are not modelled. They appear as noise and lower the R².
- Advice is advisory. The app never changes heat-pump settings.

## Persistence

- Samples: `/data/thermia.sqlite3`, kept for 400 days.
- Trained models: `/data/thermia_models_v2.joblib`, retrained every six hours.
- Both are included in Home Assistant backups of the app.

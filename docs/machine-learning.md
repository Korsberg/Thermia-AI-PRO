# AI and machine learning in Thermia AI PRO

This page describes what v0.7.0 implements. Everything runs locally on the Home Assistant host. No cloud service and no language model are used.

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
| House model | Grey-box least squares | Time constant, cooling rate, kWh per stored °C | 60 three-hour windows |
| Heating curve | Regression of daily room deviation against outdoor temperature | Whether the curve is too flat or too steep, or offset | 10 days, 5 °C spread |
| Defrost baseline | Rates per outdoor-temperature band | Normal defrosts per day; flags at least double the normal rate | 12 h per band |
| Gateway anomalies | Isolation Forest | Unusual hours of bus coverage, dropped frames, heap and frame age | 168 hours |

### House model

On three-hour windows, the model fits

ΔT_room = a · Σ(T_out − T_room) · Δt + b · E_heat + c

- `1/a` is the house's time constant in hours.
- `b` is the room-temperature rise per kWh of electricity.
- `c` absorbs constant gains.

Hourly means are centred mid-hour, so the window is weighted 0.5, 1, 1, 0.5. In the development test with a simulated house (true time constant 60 h), the model estimated 63 h.

### Model status

Each model reports two separate things: whether it has enough data, and whether its result is approved. A model with enough data is still rejected if its parameters are implausible, for example a negative or unrealistically long time constant. The house model is the most sensitive: when the heat pump holds the room temperature very steady, there is little signal to separate the time constant from noise. Periods with a controlled change of the setpoint, such as a scheduled setback, give the model the signal it needs.

### Validation

The hourly model and the house model are fitted on the oldest 80 % of the data and evaluated on the newest 20 %. Their error is compared with a simple baseline: the mean kWh per 2 °C outdoor band for the hourly model, and the mean temperature change for the house model. Only after that are they refitted on all the data.

## Radiator model and local curve adjustments

The model uses hours with at least 20 minutes of space heating in which the room temperature is stable (within 0.2 °C from the hour before to the hour after). In those hours the radiators give off what the house loses:

duty · (T_mean − T_room)^1.3 = c · (T_room − T_out) − g

- `duty` is the share of the hour in space-heating mode.
- `T_mean` is the mean of supply and return.
- `c` is the ratio of the house's heat loss to the radiator constant.
- `g` is free heat, such as sun and people.

The supply–return difference is modelled as proportional to the radiator output.

Solving for duty = 1 gives the supply temperature needed to hold the room sensor's setpoint at each outdoor temperature. At +5, 0 and −5 °C this is compared with the median supply the pump delivered in stable hours, which needs at least 6 hours within ±2.5 °C of that point. The difference is the suggested change to CURVE +5, 0 or −5, rounded and limited to ±5 °C, and only shown when it is at least 1.5 °C. CURVE and the setpoint are not changed. Rows outside the observed outdoor range are labelled as calculated. In the development test with a simulated house, the model reproduced the known supply need at 0 °C to within 1 °C.

## Usage vs price, hot water and room temperature

- **Usage vs price**: each hour's heating and hot-water kWh is valued at the price that applied. It is compared with the day's average price and with the most expensive quarter of that day's hours.
- **Hot-water start/stop**: the tank temperature just before each full charge and the highest value during it, on whichever tank sensor (top or middle) changes most.
- **Room temperature and cost**: the energy signature's kWh per degree applies equally to a change indoors. It is checked against the house model as a/b · 24 h and valued at the average price paid for heating.

## Price advice

The app reads a price list with 15-minute slots, including fees, and averages it per hour. It looks for the most expensive 3-hour block in the next 24 hours and the cheapest 3-hour block in the 12 hours before it.

With a ready house model, the app estimates the gain from preheating by +0.5 °C:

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

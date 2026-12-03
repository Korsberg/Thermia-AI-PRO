# AI and machine learning in Thermia AI PRO

This page describes what v0.6.0 implements. Everything runs locally on the Home Assistant host. No cloud service and no language model are used.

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

### Validation

The hourly model and the house model are fitted on the oldest 80 % of the data and evaluated on the newest 20 %. Their error is compared with a simple baseline: the mean kWh per 2 °C outdoor band for the hourly model, and the mean temperature change for the house model. Only after that are they refitted on all the data.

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

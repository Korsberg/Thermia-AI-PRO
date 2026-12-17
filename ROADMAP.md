# Roadmap

## Done (v0.6.0–v0.8.0)

- [x] Local HAOS app with persistent history and bus verification
- [x] Energy per hour and day, split into heating and hot water, with cost
- [x] Energy signature and hourly consumption model
- [x] Thermal house model and heating curve analysis
- [x] Electricity price advice (preheating, hot-water timing)
- [x] Defrost and compressor baselines
- [x] Gateway health with anomaly detection
- [x] Swedish assistant and AI report
- [x] Optional Home Assistant sensors
- [x] Radiator model with suggested local curve adjustments (v0.6.4)
- [x] Usage vs price, hot-water start/stop and room temperature cost (v0.6.3)
- [x] Hot-water extra charges, TOP-UP and immersion heater kept apart (v0.6.5–v0.6.7)
- [x] Circulation-pump candidates, logged curve changes and model status that separates data from approval (v0.6.8–v0.6.9)
- [x] Defrost counter and the three immersion-heater candidates with observed periods (v0.7.0)
- [x] House model measured on free cooling, approval requires skill; setback analysis for calendar 4 with counterfactual Gradient Boosting and uncertainty; setback-active flag and setback temperature stored (v0.7.1–v0.7.4)
- [x] Digital twin with gateway firmware V74 values, confirmed vs unknown states (v0.7.5–v0.7.8)
- [x] Electricity forecast for the heat pump from the weather forecast, logged and compared with the outcome (v0.8.0)

## Now

- [ ] Field validation on the development installation through the winter (running since 2026-12-03)
- [ ] Compare the house model, price advice and curve suggestions with real tests made through the gateway's write controls
- [ ] Weekday setback test from 2026-12-14: the heat pump's own calendar lowers the room setpoint from 21 to 19 °C on weekdays 06:30–11:00, and from 2026-12-17 also 16:30–20:30. Weekends stay at 21 °C. The setback analysis measures the net effect; first results are preliminary (0.9 ± 2.4 kWh per morning setback after 3 setbacks)
- [ ] Check whether the gateway bus drops briefly when a calendar period starts or ends (seen once at 11:00 on 2026-12-17)

## Next

- [ ] Advisory preheating plan published as `sensor.thermia_ai_*` (when and by how much, with the expected saving), once the house model is approved. The app itself stays read-only; any write is done by a separate Home Assistant automation that the user enables, with hard limits
- [ ] Avoid overlaps with the heat pump's calendar periods in any suggestion (the periods are read from v0.7.1)
- [ ] Compare the room unit's own 0x0A temperature and displayed setpoint with the regular room temperature
- [ ] Notifications for warnings (through the optional HA sensors)
- [ ] Use the weather forecast for tomorrow's consumption and cost
- [ ] COP and delivered heat, only if a measured water flow becomes available
- [ ] Measure the effect of each tested piece of advice: before and after, with weather taken into account
- [ ] Generic setup for other installations (entity mapping without development defaults)
- [ ] Reviewed HAOS app repository and versioned releases

## Later

- [ ] Optional local language model for free-form questions, if the hardware allows it
- [ ] Optional advisory-to-action workflow that the user approves every time (never automatic)

All analytics remain advisory. Milestones are provisional, not release commitments.

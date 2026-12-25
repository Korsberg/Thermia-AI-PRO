# Roadmap

## Done (v0.6.0–v0.7.21.3)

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
- [x] Digital twin aligned with gateway firmware V74, with confirmed / unknown / idle states (v0.7.5–v0.7.8)
- [x] House model free cooling on minute-level stops of 40 minutes or more (v0.7.9)
- [x] Read-only Battery & heat tab: PS-LITE context, battery counters, grid import, car status shown separately (v0.7.10–v0.7.14)
- [x] Advice tab, before/after follow-up, 7-day cost picture and pump health against the installation's own history (v0.7.15)
- [x] Safer advice: two consecutive readings before a setting change is logged; costs marked unknown when coverage is missing (v0.7.16–v0.7.19.1)
- [x] Multi-model hourly comparison (rule of thumb, Ridge, Gradient Boosting, Random Forest, Extra Trees), 4-fold chronological validation, Curve / Models / Maintenance tabs, data quality and diagnostics (v0.7.20)
- [x] Model verification and continuous learning: raw minute history kept by default, untouched 20 % final test, immutable 1 h and 24 h forecast log, RC / free-cooling / energy-signature cross-check, read-only PS-LITE verification, Forecasts tab, low-priority background training, pinned ML dependencies (v0.7.21)
- [x] Verified backup guard before any opt-in thinning; stricter immutable forecast trigger (v0.7.21.1)
- [x] Fresh verified snapshot under the write lock before opt-in thinning, with atomic delete and aggregation; RC ±30 % COP scenario interval; DST-safe 24 h reference (v0.7.21.2)
- [x] AI Self-Check: 7-day vs previous 28-day frozen outcomes for 1 h and 24 h, MAE and 80 % interval coverage thresholds, grey/green/yellow/red status, warnings on Overview, Advice, Forecasts and Assistant (v0.7.21.3)

## Now

- [ ] Field validation on the development installation through the winter (running since 2026-12-03)
- [ ] Compare the house model, price advice and curve suggestions with real tests made through the gateway's write controls
- [ ] Weekday setback test from 2026-12-14: the heat pump's own calendar lowers the room setpoint from 21 to 19 °C on weekdays 06:30–11:00, and from 2026-12-17 also 16:30–20:30. Weekends stay at 21 °C. The setback analysis measures the net effect; first results were preliminary (0.9 ± 2.4 kWh per morning setback after 3 setbacks). Later versions keep setback and curve advice as a hypothesis until the effect is larger than the uncertainty
- [ ] Collect enough frozen forecast outcomes for the 28-day ML verdict and for AI Self-Check (grey until at least 5 of 7 and 14 of 28 qualified days exist)
- [ ] Keep `thin_old_data` off on the development installation so raw minute history is preserved

## Next

- [ ] Advisory preheating plan published as `sensor.thermia_ai_*` (when and by how much, with the expected saving), once the house model is approved. The app itself stays read-only; any write is done by a separate Home Assistant automation that the user enables, with hard limits
- [ ] Avoid overlaps with the heat pump's calendar periods in any suggestion (the periods are read from v0.7.1)
- [ ] Compare the room unit's own 0x0A temperature and displayed setpoint with the regular room temperature
- [ ] Notifications for warnings (through the optional HA sensors)
- [ ] Use the weather forecast for tomorrow's consumption and cost (forecasts today use measured outdoor temperature only)
- [ ] COP and delivered heat, only if a measured water flow becomes available
- [ ] Measure the effect of each tested piece of advice: before and after, with weather taken into account
- [ ] Generic setup for other installations (entity mapping without development defaults)
- [ ] Reviewed HAOS app repository and versioned releases
- [ ] Refresh dashboard screenshots for the tabs added from v0.7.10 (Advice, Battery & heat, Curve, Models, Forecasts, Maintenance) and for the current Overview

## Later

- [ ] Optional local language model for free-form questions, if the hardware allows it
- [ ] Optional advisory-to-action workflow that the user approves every time (never automatic)
- [ ] Optional RC-model inputs from sensors that already exist (solar production as a proxy for sunlight, night-only free cooling, humidity for defrost share) — suggestions only, not implemented

All analytics remain advisory. Milestones are provisional, not release commitments.

# Roadmap

## Done (v0.6.0–v0.6.4)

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

## Now

- [ ] Field validation on the development installation through the winter (running since 2026-12-03)
- [ ] Compare the house model, price advice and curve suggestions with real tests made through the gateway's write controls

## Next


- [ ] Notifications for warnings (through the optional HA sensors)
- [ ] Use the weather forecast for tomorrow's consumption and cost
- [ ] Measure the effect of each tested piece of advice: before and after, with weather taken into account
- [ ] Generic setup for other installations (entity mapping without development defaults)
- [ ] Reviewed HAOS app repository and versioned releases

## Later

- [ ] Optional local language model for free-form questions, if the hardware allows it
- [ ] Optional advisory-to-action workflow that the user approves every time (never automatic)

All analytics remain advisory. Milestones are provisional, not release commitments.

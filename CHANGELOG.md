# Changelog

These are development milestones. No downloadable releases are published in this repository yet.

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

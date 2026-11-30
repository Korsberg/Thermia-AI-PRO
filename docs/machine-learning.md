# AI and Machine Learning — Design Vision

This document describes planned capabilities, not features already delivered in v0.1.3.

## Local learning pipeline

Home Assistant entities → validated observations → SQLite history → feature extraction → adaptive models → confidence assessment → dashboard and advisory summaries.

The HAOS host performs model training and inference locally. The ESP32-S3 remains responsible for gateway communication and real-time diagnostics. No cloud AI service is required.

## Intelligence modules

| Module | Planned learning and analysis |
| --- | --- |
| House | Estimate thermal inertia, cooling rate and temperature recovery from historical observations. |
| Heating | Learn outdoor-temperature-dependent flow temperature and room-temperature response during pure space heating. |
| Compressor | Establish normal frequency, runtime and cycle patterns under comparable operating conditions. |
| Hot water | Learn heating-cycle duration, tank temperature recovery and standby cooling. |
| Defrost | Establish typical intervals, duration and post-defrost recovery under comparable conditions. |
| Energy | Optionally correlate measured electricity use with operating modes and weather. |
| Advisor | Explain deviations, confidence and possible improvements without issuing control commands. |

## Model strategy

Start with interpretable statistical baselines, robust rolling statistics and regression. Introduce lightweight anomaly detection and predictive models only after sufficient validated data is available. Compare models against held-out chronological observations and simple baselines.

The system must distinguish space heating, domestic hot water, defrost and ambiguous modes. Missing values and stale measurements must not be silently treated as valid data. Bus activity alone does not establish individual sensor freshness.

Weather, solar gains, ventilation, occupancy and other heat sources may confound house models. Predictions must expose uncertainty. Electrical consumption or COP must not be inferred as measured quantities without appropriate instrumentation.

## Learning and persistence

Collect observations continuously, initially at 60-second intervals. Evaluate models periodically and retain versioned model parameters and training metadata on the HAOS host. Persistent model storage, retraining and recovery are planned features.

A preliminary baseline may emerge after days of representative operation; robust house models may require weeks or seasonal coverage. These are expectations, not guaranteed learning times.

## Safety

Read-only advisory analytics. No additional RS485 traffic, no automatic parameter writes, and no autonomous heat pump control. Recommendations must remain distinguishable from measured facts.

## Current implementation

v0.1.3 provides collection, SQLite history, communication diagnostics and a dashboard. Machine learning, predictive models and learned recommendations are future development.

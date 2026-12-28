# Scenario AIDV-SCN-002 — Predictive component-health advisory

**Related use cases:** AIDV-UC-005, AIDV-UC-006, AIDV-UC-011, AIDV-UC-012  
**Authority:** read-only monitoring and advisory  
**Status:** design scenario; no actual fleet data or production model included

## Actors and goal

The vehicle observes a trend that may indicate degradation. AIDV correlates approved signals and diagnostic events, estimates uncertainty and recommends an inspection or further diagnostic test.

## Flow

1. Vehicle signals and diagnostic events enter the context service.
2. Data contracts validate source, timestamp, vehicle variant, units and signal quality.
3. Health models run only when their required inputs and operating envelope are satisfied.
4. An anomaly detector identifies a trend; a second specialist checks whether the pattern is plausible.
5. A diagnostic retrieval service finds relevant approved service information for the exact vehicle variant.
6. Orchestrator ranks hypotheses and identifies missing evidence.
7. AIDV presents a source-linked advisory with uncertainty and next suggested check.
8. Driver or fleet operator schedules service; technician validates through the approved diagnostic process.
9. Confirmed repair/outcome may become a governed engineering data point, subject to data rights and privacy.

## Alternate and failure paths

- Model disagreement: show uncertainty or suppress the alert; never claim a confirmed fault.
- No valid service information: state that the recommendation is incomplete.
- False positive review: record issue and update candidate dataset only through governed change control.
- No network: local advisory can use onboard records; do not require backend availability.
- High-impact safety fault: conventional warning and validated vehicle protection remain authoritative.

## Verification

Evaluate precision/recall, calibration, alert lead time, false-alert burden, variant correctness, technician acceptance, privacy controls and offline operation.

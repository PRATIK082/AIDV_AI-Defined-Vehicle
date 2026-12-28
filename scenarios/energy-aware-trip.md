# Scenario AIDV-SCN-001 — Energy-aware trip and battery preconditioning

**Related use cases:** AIDV-UC-008, AIDV-UC-009  
**Authority:** advisory planning plus an optional bounded thermal service request  
**Status:** design scenario; not implemented or vehicle-validated

## Actors and goal

A driver plans a long EV trip. AIDV estimates energy demand, identifies charging options and may recommend battery preconditioning before an intended charging stop.

## Preconditions

- Vehicle is parked or in an allowed operating mode for planning.
- Battery state and thermal signals are available with valid timestamps.
- Route, ambient conditions and charger information have source and freshness metadata.
- Driver profile and preferences are used only under the applicable permissions.
- BMS and thermal controller remain authoritative for limits and execution.

## Flow

1. Driver states destination or selects a route.
2. AIDV resolves intent and confirms ambiguous details.
3. Context service obtains route, grade, traffic, weather, battery state, payload and vehicle configuration.
4. Data quality service validates source age, units, missing values and plausibility.
5. Range/energy model produces a distribution or bounded estimate, not a single certain number.
6. Charging planner ranks available charging options and exposes assumptions.
7. Thermal model estimates whether preconditioning could help, including energy and comfort trade-offs.
8. AIDV presents a plan and uncertainty to the driver.
9. Driver selects or edits the plan.
10. AIDV sends a bounded preconditioning request only through the registered vehicle service.
11. BMS/thermal controller checks vehicle state and limits, then independently accepts, limits or rejects.
12. AIDV reports the actual service response and monitors the post-condition.

## Alternate and failure paths

- Cloud/weather/charger data unavailable: use onboard data and clearly label reduced confidence.
- Battery signal stale or contradictory: do not issue a thermal request; show planning limitation.
- Driver rejects recommendation: preserve existing vehicle operation.
- BMS rejects request: explain that preconditioning was not started; do not report completion.
- Route changes: invalidate old prediction and recalculate.
- HPC or agent failure: retain normal BMS, navigation and manual controls.

## Verification

Measure range-estimation error, plan usefulness, energy overhead, thermal constraint compliance, driver override, stale-data handling, service rejection handling and offline behaviour.

# Vehicle Data and Context

Define a semantic, time-aware and privacy-aware data foundation.

Every signal/event should carry an identifier, schema revision, unit, coordinate frame where relevant, timestamp and clock domain, validity, source, calibration state, quality flags, sampling/update rate, security classification and retention policy.

The vehicle context service must distinguish valid, degraded, unknown and invalid state. Never silently convert missing data into a trusted value. Use pseudonymous references and data minimisation for vehicle and occupant context.

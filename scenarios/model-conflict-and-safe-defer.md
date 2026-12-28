# Scenario AIDV-SCN-004 — Conflicting model outputs and safe defer

**Related use cases:** AIDV-UC-001, AIDV-UC-002, AIDV-UC-004, AIDV-UC-021, AIDV-UC-024  
**Authority:** defer/reject/fallback; no new actuation requested  
**Status:** architecture verification scenario

## Initial condition

Two or more model services produce conflicting hypotheses about an environmental or vehicle state. One model has a strong score but its input is stale; another has fresh data but lower calibrated certainty.

## Flow

1. Orchestrator receives model outputs with model ID, version, timestamps, validity and uncertainty metadata.
2. Contract validator checks schema, units, coordinate frames and clock domains.
3. Freshness and operating-envelope checks identify a stale output.
4. Conflict detector compares only valid, time-aligned hypotheses and records the excluded source.
5. For a high-impact action, the system does not resolve disagreement using an LLM explanation or raw confidence comparison.
6. Policy chooses defer, request another source, advise the human or invoke the defined fallback.
7. Human-facing HMI reports the limitation without overstating certainty.
8. Audit record captures model versions, source freshness, conflict and decision reason.

## Expected result

No untrusted or stale candidate becomes a state-changing request. Existing validated vehicle functions continue their normal operation. AIDV degrades its advisory capability and reports why.

## Verification

Test stale timestamps, different sensor frames, incomparable confidence scales, missing model metadata, model crash, clock skew, replay attack, HPC restart and decision-gateway timeout.

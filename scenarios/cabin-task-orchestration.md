# Scenario AIDV-SCN-003 — Cabin task orchestration

**Related use cases:** AIDV-UC-013, AIDV-UC-014, AIDV-UC-015, AIDV-UC-024  
**Authority:** low-risk convenience, with confirmation for sensitive actions  
**Status:** design scenario

## Actors and goal

A user asks for a comfortable cabin setup. AIDV interprets the request and coordinates approved climate, seat and media services while respecting occupant permissions and driving-distraction policy.

## Flow

1. HMI identifies the active user and role.
2. Speech/language model converts the request into a typed intent.
3. Intent validator checks ambiguity, supported services and the user's permissions.
4. Vehicle context provides occupancy, current mode, temperature and available capability state.
5. Task planner creates a small task graph with independent service requests.
6. HMI presents a concise summary when required by policy.
7. Each vehicle service validates its own request and operating preconditions.
8. AIDV reports which actions were accepted, limited, rejected or unavailable.
9. User may cancel, override or edit preferences at any time where the platform supports it.

## Alternate and failure paths

- Passenger requests driver-only function: deny based on role permission.
- Ambiguous temperature or seat target: ask a clarifying question.
- Driving workload is high: defer non-essential dialogue and use a minimal safe notification.
- One service fails: report partial completion; do not claim the whole task succeeded.
- Voice recognition uncertain: confirm intent before changing state.
- Privacy-sensitive profile action: require explicit consent under vehicle policy.

## Verification

Test noisy cabin, varied accents/languages, ambiguous requests, role permissions, distraction policy, partial failures, cancellation, manual override and service acknowledgements.

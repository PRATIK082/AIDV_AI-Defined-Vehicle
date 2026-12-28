# AIDV Decision Orchestration and Multi-Model Decision System

## 1. Objective

Define how an AIDV receives information from multiple vehicle domains, interprets a human or system goal, creates candidate decisions, resolves conflicts and turns only permitted requests into physical vehicle services.

AIDV should not be implemented as an unconstrained collection of autonomous agents voting on vehicle control. The orchestration layer coordinates specialist computations; independent deterministic policy and vehicle functions retain authority.

## 2. Decision loop

~~~mermaid
flowchart TD
  A[Sensor, signal, diagnostics, human goal, connected data] --> B[Timestamp, authenticate, normalise]
  B --> C[Data quality, freshness, plausibility, calibration]
  C -->|invalid / stale / conflict| X[Reject input, request alternate source, degrade]
  C --> D[Vehicle and environment context]
  D --> E[Parallel specialist inference]
  E --> F[Prediction and uncertainty assessment]
  F --> G[Candidate action / advisory generation]
  G --> H[Policy, ODD, permissions and constraints]
  H --> I[Independent safety and plausibility supervision]
  I --> J[Priority arbitration and conflict resolution]
  J --> K{Action class and preconditions}
  K -->|Information / advice| L[Explain to human]
  K -->|Sensitive or ambiguous| M[Request confirmation / hand back]
  K -->|Authorised bounded capability| N[Command shaping and gateway]
  K -->|Rejected / unsafe| X
  N --> O[Existing vehicle service and deterministic controller]
  O --> P[Feedback, outcome and post-condition checks]
  P --> Q[Audit, health monitoring and user explanation]
  Q --> D
~~~

The loop runs at different rates. A real-time control loop must not wait for an LLM, cloud call or slow agent chain. The fast vehicle-control path and the slower AI orchestration path must have explicit timing and authority boundaries.

## 3. Decision input envelope

Each input should include:

- Source identity, source type and trust level.
- Signal/event identifier and schema version.
- Value, units, coordinate frame and quality flags.
- Measurement timestamp, clock domain and age.
- Validity window and calibration/version reference.
- Vehicle mode and relevant environmental context.
- Security/privacy classification and access policy.
- Provenance and correlation ID.

A missing or stale input must not be silently substituted with a fabricated value. The context service should preserve the fact that data is unknown.

## 4. Specialist model collaboration

A decision may invoke parallel or sequential specialists:

- Perception specialist: What is observable?
- State-estimation specialist: What is the current state?
- Prediction specialist: What may happen next?
- Risk specialist: What hazards or policy conditions may apply?
- Domain specialist: What is the likely battery/chassis/powertrain/cabin condition?
- Optimiser/planner: Which candidate best meets the objective under constraints?
- Language interface: What did the human request, and how can the outcome be explained?

The orchestrator passes structured contracts, not informal free-form prompts as the authoritative data channel. Each model returns provenance, uncertainty and validity. The orchestrator may reject an output if it is stale, malformed, outside the model's declared domain or incompatible with the current software baseline.

### Multi-model conflict handling

1. Compare model versions, input freshness and operating envelopes.
2. Check whether outputs refer to the same time, frame, units and vehicle state.
3. Apply source-specific validity and confidence calibration; do not compare raw confidence scores from different models as if they were equivalent.
4. Detect disagreement and estimate the consequence of acting on each hypothesis.
5. Prefer a conservative deterministic fallback or request another source when disagreement affects a high-impact decision.
6. Keep a record of the selected hypothesis and rejection reason.
7. Never let a language model resolve a safety-critical conflict by persuasive wording.

## 5. Decision priority and arbitration

A policy stack should be configured for the vehicle programme. A generic reference priority is:

1. Immediate safety constraints and validated vehicle protection functions.
2. Applicable legal, regulatory and operating-domain constraints.
3. Vehicle-state, actuator, power, thermal and component protection limits.
4. Explicit driver commands and authorised human intervention, subject to safety and operating constraints.
5. Approved trip/task goals and fleet policy.
6. Energy, efficiency, comfort and convenience optimisation.
7. Personalisation and non-essential preferences.

This is not a universal legal priority order. The vehicle safety concept, relevant regulation, ODD and human-factors analysis define the authoritative order for each function.

A candidate action must have an explicit outcome:
- **ALLOW:** request satisfies policy and contract.
- **LIMIT:** reshape it to a safe, permitted range or reduced scope.
- **ADVISE:** do not actuate; explain a recommendation.
- **CONFIRM:** require a human decision before a permitted action.
- **DEFER:** wait for a condition or valid source.
- **REJECT:** unsafe, unauthorised, malformed, stale or outside scope.
- **FALLBACK:** transfer to a predefined deterministic function or degraded mode.

## 6. Action classes and authority

| Class | Examples | AIDV authority pattern | Human involvement |
|---|---|---|---|
| Read-only information | Explain warning, summarise battery status | Read-only data contracts | Human may request detail |
| Advisory | Suggest charge stop, service visit, alternate route | Recommendation only | Human chooses |
| Low-risk convenience | Approved media, seat profile or climate preference | Allowlisted, bounded service with state checks | Consent/profile settings; override |
| Sensitive service | Remote unlock, data sharing, route sharing, payment | Strong authentication and explicit confirmation/policy | Explicit user confirmation |
| Vehicle mode / energy request | Request efficiency mode or pre-conditioning | Bounded proposal to authoritative service | Confirmation or programme-specific policy |
| Safety-related driving action | Steering, braking, torque, restraint or automated manoeuvre | Only within separately engineered ADAS/AD and safety architecture | Defined driver handover/override model |

Confidence is not authority. A model can be confident and wrong; an allowed action must satisfy the independent contract and safety rules.

## 7. Pseudocode for a bounded decision gateway

~~~text
function evaluate(request, vehicle_context, policy):
    if not authenticated(request.caller):
        return REJECT("caller_not_authenticated")

    if not schema_valid(request):
        return REJECT("invalid_contract")

    if request.expired or request.deadline_missed:
        return REJECT("expired_request")

    if not inputs_fresh_and_valid(request.input_refs):
        return DEFER_OR_FALLBACK("invalid_or_stale_context")

    capability = policy.lookup(request.capability_id)
    if capability is None or not capability.enabled:
        return REJECT("capability_not_registered")

    if not caller_has_permission(request.caller, capability):
        return REJECT("permission_denied")

    if not preconditions_hold(capability, vehicle_context):
        return DEFER_OR_ADVISE("precondition_failed")

    candidate = apply_programme_constraints(request, vehicle_context)
    if independent_monitor_detects_violation(candidate):
        return REJECT_OR_FALLBACK("constraint_violation")

    decision = arbitrate(candidate, current_vehicle_requests, policy)
    if decision.requires_human_confirmation:
        return CONFIRM(decision.explanation)

    if decision.outcome == ALLOW or decision.outcome == LIMIT:
        return send_bounded_request_to_authoritative_vehicle_service(decision)

    return decision
~~~

This is explanatory pseudocode, not production-ready control software. Each implementation requires concurrency, timing, fault handling, authentication, memory safety and verification appropriate to its target.

## 8. Decision record and explainability

For every high-impact or state-changing request, preserve a privacy-aware decision record:

- Request ID and requesting principal.
- Capability and policy version.
- Input references, timestamps and validity.
- Model IDs/versions and output references.
- Candidate actions and constraints evaluated.
- Final outcome, reason code and any limiting transformation.
- Human confirmation/override record where applicable.
- Downstream service acknowledgement and post-condition.
- Software/model baseline and event correlation ID.

The user-facing explanation should be concise and truthful: what was observed, what the system recommended or requested, what actually happened, and what remains uncertain. Do not expose confidential model internals or imply certainty that the evidence does not support.

## 9. Timing classes

| Workload | Timing design |
|---|---|
| Safety-related local control | Programme-defined deterministic real-time deadline; independent of LLM availability |
| Local perception and state estimation | Bounded periodic/streaming inference with monitored deadlines |
| Vehicle-wide prediction/optimisation | Scheduled or event-triggered; explicit age and deadline limits |
| Human language interaction | Responsive but non-authoritative; may defer or cancel |
| Fleet/cloud processing | Asynchronous; never a dependency for immediate safe vehicle action |

## 10. Verification scenarios

Test at least: stale and contradictory signals; out-of-order messages; model disagreement; low confidence; OOD inputs; spoofed caller; invalid capability; simultaneous competing requests; driver override; human non-response; central HPC restart; accelerator fault; network partition; thermal throttling; low-voltage event; cloud loss; model/runtime mismatch; OTA rollback; and unexpected post-condition after a request.

For each test, define initial conditions, injected fault, expected decision, expected vehicle state, maximum response time and collected evidence.

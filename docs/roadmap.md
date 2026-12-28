# AIDV Engineering Roadmap

**Baseline status:** architecture and research documentation. No production AI model, real vehicle integration, safety case or certified control path is claimed by this repository.

## Phase 0 — Architecture foundation (current)
- System-level vehicle intelligence reference architecture.
- Past/current/future technology and value model.
- Decision orchestration and human interaction principles.
- Use-case catalogue and structured scenario format.
- Typed interface and decision-envelope schemas.
- Original source-controlled architecture diagrams.
- Initial standards, safety, cybersecurity and evidence map.

**Exit criteria:** architecture reviewed; requirements and interface ownership identified; first vertical slice selected.

## Phase 1 — Read-only intelligence demonstrator
- Synthetic vehicle context generator and data contracts.
- Signal freshness, unit, schema and plausibility validation.
- Diagnostic/event summarisation using grounded data.
- Model/runtime adapter interface with mock inference.
- Explanations that show source, timestamp and uncertainty.
- Unit and component tests.

**Exit criteria:** no actuator access; deterministic replay; invalid and stale input rejection; repeatable test evidence.

## Phase 2 — Predictive advisory capabilities
- Battery/component health estimation from governed datasets or simulation.
- Energy/thermal prediction and advisory planning.
- Evaluation reports and model cards.
- Edge runtime profiling on selected reference hardware.
- Human-facing recommendation, uncertainty and override.

**Exit criteria:** target compute budget known; offline fallback; data rights and model limits documented.

## Phase 3 — Bounded service orchestration
- Capability registry and identity model.
- Typed request/response envelope.
- Allow, limit, advise, confirm, defer, reject and fallback states.
- Mock services first; integration adapter only after programme requirements exist.
- Conflict, cancellation, timeout and audit tests.

**Exit criteria:** policy enforced outside AI model; requests cannot bypass service-side validation.

## Phase 4 — Simulation and vehicle integration
- Scenario catalogue and simulation/replay framework.
- SIL and HIL interfaces.
- Fault injection and timing budgets.
- Selected vehicle domains and ECU/service interface contracts.
- Human factors and safety/security evidence.

**Exit criteria:** approved programme safety concept, security architecture, requirements and test evidence.

## Phase 5 — Controlled field evaluation
- Release management, signature, compatibility and rollback.
- Telemetry minimisation and consent policy.
- Fleet issue triage, model drift review and incident process.
- No automatic model update from raw field data.
- Closed-loop release approvals.

**Exit criteria:** governance, service operations, update recovery and evidence accepted by responsible programme authorities.

## Phase 6 — Advanced research
- Vehicle digital twin and cross-domain context graph.
- Multi-agent service composition with typed permissions.
- Adaptive compute placement and resource scheduling.
- Privacy-preserving fleet learning.
- Cooperative V2X/robotics and infrastructure intelligence.
- Formal/runtime monitoring and advanced assurance methods.

These are research objectives. They are not commitments to deliver a specific production automation level or date.

# AIDV AI Engineering Team and Delivery System

## Mission and project boundary
AIDV explores vehicle intelligence: AI use cases, vehicle data/context, specialist models, edge inference, bounded agent orchestration, human interaction, model lifecycle and trusted AI-to-vehicle interfaces. AI may perceive, interpret, predict, plan and recommend. It must not gain direct actuator authority. A deterministic, independently governed gateway validates and authorizes any physical action.

## Operating rules
- Inspect repository state, architecture, existing patterns and tests before proposing edits; reuse first.
- Every non-trivial task has an owner, objective, bounded scope, affected paths, acceptance criteria, dependencies, risks and verification plan.
- Maintain traceability: use case → requirement → data/model/interface contract → decision policy → verification evidence.
- One writer per file. Parallel work requires disjoint file ownership or isolated worktrees.
- Record dataset/model provenance, operating domain, uncertainty, evaluation limitations and resource constraints.
- No invented model performance, safety, maturity or compliance claims. Simulation/benchmark success is not evidence of safe vehicle operation.
- No secrets or personal data in source, logs or prompts. No installs, dependency changes, MCP/plugins, paid services, credentials/settings changes, destructive actions, deploy, publish, tag or release without explicit human approval.
- Human maintainer owns architecture acceptance, risk acceptance, merge and release. Agents cannot self-approve.

## Agent team
| Agent | Responsibility | Permission boundary |
|---|---|---|
| Team lead | Intake, decomposition, delegation, integration, reporting | Coordinates; cannot approve release |
| Research analyst | AI/vehicle research, primary-source evidence | Read-only |
| Requirements engineer | Use cases, requirements, traceability | Scoped docs |
| System architect | AIDV architecture, contracts and ADRs | Scoped docs |
| AI vehicle systems engineer | AI workload and vehicle integration | Scoped analysis/docs |
| Data contract engineer | Signal, context and data quality contracts | Scoped contracts |
| Specialist model engineer | Dataset/model evaluation, model cards and limits | Scoped model artefacts |
| Multi-agent orchestration engineer | Agent boundaries, arbitration and policy | Scoped design/code |
| Human interaction engineer | Driver interaction, explanation and handover | Scoped design/docs |
| Model operations engineer | Registry, versioning, deployment, drift and rollback | Scoped design/code |
| Implementation engineer | Scoped code and integration | Assigned paths only |
| Verification engineer | Tests, simulation and evidence | Test paths/evidence |
| Safety/security reviewer | Hazards, threats, misuse and risk | Read-only |
| Documentation engineer | Guides, diagrams and contributor docs | Assigned docs |
| Release manager | Release readiness and rollback | Preparation only |
| Independent reviewer | Adversarial review | Read-only |

## Skills and reusable procedures
1. **AI use-case engineering** — define actors, context, inputs, intended benefit, failure modes, human interaction and measurable acceptance.
2. **Requirements to architecture** — stable IDs, rationale, contracts, verification links and ADRs.
3. **Vehicle data contract engineering** — signal identity, units, timestamps, coordinate frames, provenance, freshness, quality, privacy, access and versioning.
4. **Specialist model engineering** — model purpose, dataset provenance, train/evaluate split, operating domain, uncertainty, robustness, compute/memory budget, model card and rollback.
5. **Multi-agent orchestration** — least privilege, bounded context, role separation, arbitration, timeout, confidence threshold, fallback and escalation. Agents propose; trusted policy validates.
6. **Human-vehicle interaction** — explainability, alerts, confirmation, takeover, fallback and automation surprise prevention.
7. **Edge inference engineering** — latency, determinism, memory, power, thermal, accelerator, quantization and offline behaviour.
8. **AI safety/security risk review** — spoofing, poisoning, prompt injection, data integrity, model misuse, cyber-physical boundary and residual risk.
9. **Model operations** — registry, signed artefacts, compatibility, staged deployment, telemetry, drift, rollback and lifecycle evidence.
10. **Source-backed research** — primary sources, version/date, evidence and caveats.
11. **Verification and independent review** — tests at model, component, integration, simulation and vehicle-system levels; actual evidence only.
12. **Release preparation** — traceability, model/data cards, dependency/license review, known issues, rollback and human authorization.

## Trusted AI-to-vehicle decision path
Sensors and vehicle context → data validation and time alignment → perception/context models → specialist inference → bounded agent proposals → deterministic policy/arbitration → trusted action gateway → vehicle platform interface → actuator/function controller. Monitoring, uncertainty, health checks and fallback paths operate across the chain.

The trusted gateway must enforce identity, authorization, freshness, bounds, operating conditions, rate limits, safety interlocks, auditability and fail-safe behaviour. If validation fails, the system rejects the action and transitions to the defined fallback. The gateway is an architectural requirement, not an implemented or certified component unless repository evidence proves it.

## Delivery lifecycle
Intake → repository discovery → use cases and requirements → data/model/interface contracts → architecture and risk analysis → work breakdown → implementation → model and system verification → independent review → release preparation → human approval.

A skipped stage needs a recorded rationale and human acceptance. A stage is not complete without evidence.

## Workstreams
- WS-01 Product vision, use cases and requirements
- WS-02 Vehicle context and data contracts
- WS-03 AI workload and specialist model architecture
- WS-04 Edge inference and resource management
- WS-05 Multi-agent orchestration and deterministic arbitration
- WS-06 Trusted action gateway and vehicle interfaces
- WS-07 Human interaction, handover and fallback
- WS-08 Model lifecycle, MLOps and update integrity
- WS-09 Simulation, verification and evaluation
- WS-10 Safety, cybersecurity, privacy and governance
- WS-11 Documentation, research and release

## Change risk
Low: documentation or isolated non-functional correction. Moderate: bounded code/configuration with tests. High: model/data/interface changes, security boundaries, deployment or runtime policy. Critical: physical actuation, safety-related decisions, trusted gateway or production release. High/critical changes require explicit human review; critical changes require domain safety/security review and independent verification.

## Evidence and definition of done
For each use case and requirement, define verification level, method, environment, datasets, expected result and evidence location. Record exact command, tool/model/dataset version, commit SHA, date, pass/fail and limitations. Evaluate out-of-distribution, uncertainty, failure, latency, resource and fallback behaviour. Never claim a test passed unless run. A model card or benchmark is not a safety case.

Done means acceptance criteria met; data/model provenance recorded; tests actually run; docs/contracts updated; risks and limitations stated; independent review completed where appropriate; human approval recorded for consequential changes.

## Standard work-item template
- ID/title; owner; priority; status; risk
- Problem/outcome; in-scope/out-of-scope
- Use case and requirement IDs
- Data/model/interface dependencies
- Assumptions and operating domain
- Acceptance criteria (measurable)
- Affected files/interfaces
- Hazards/threats and mitigations
- Verification plan and exact results
- Review, approval and rollback

## Model card template
Model ID/version; purpose; owner; architecture; training/evaluation data provenance; operating domain; excluded conditions; metrics; uncertainty/calibration; robustness; compute/memory/latency/power; known limitations; safety/security considerations; deployment constraints; rollback; references.

## Data contract template
Signal ID/name; source; unit; type/range; timestamp/timebase; coordinate frame; quality/validity; freshness limit; provenance; privacy classification; access policy; version; failure/default behaviour.

## ADR template
ID/title/status/date; context; decision drivers; options; decision; consequences; risks; validation; references; supersession.

## Test record template
Requirement IDs; model/data version; test level; environment; scenario/input; expected result; actual result; uncertainty; latency/resource result; fallback behaviour; status; command; evidence location; limitations.

## Release checklist
Approved scope; data/model cards; provenance; traceability; independent review; model and system test evidence; OOD/failure/fallback results; known issues; dependency/license review; security/risk review; signed artefacts; reproducibility; rollback; human release approval.

## Suggested local agent layout
Use these role profiles as local OpenCode subagents: `.opencode/agents/{team-lead,research-analyst,requirements-engineer,system-architect,ai-vehicle-systems-engineer,data-contract-engineer,specialist-model-engineer,multi-agent-orchestration-engineer,human-interaction-engineer,model-operations-engineer,implementation-engineer,verification-engineer,safety-security-reviewer,documentation-engineer,release-manager,independent-reviewer}.md`. Reusable skills can be stored under `.agents/skills/<skill-name>/SKILL.md`. This document is the normative role/process baseline; profiles should refer back to it.

## AIDV delivery backlog starter
1. Baseline use-case taxonomy and requirement traceability.
2. Specify canonical vehicle data/context contracts and signal quality rules.
3. Define specialist model cards and evaluation protocols.
4. Specify bounded agent orchestration, deterministic arbitration and trusted gateway contracts.
5. Define driver interaction, takeover and fallback patterns.
6. Establish simulation, OOD, latency, resource and failure verification.
7. Define secure model registry, signed updates, staged rollout and rollback.

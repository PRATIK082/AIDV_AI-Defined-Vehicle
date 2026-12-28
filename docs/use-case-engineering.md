# AIDV Use-Case Engineering Method

## 1. Why a formal use-case structure is needed

AIDV covers many vehicle domains and stakeholder roles. A catalogue of feature names is not enough. Each use case must define the user need, vehicle function, operational context, data, AI capability, output, authority boundary, human interaction, fallback and verification evidence.

The catalogue in ../use-cases/catalogue.yaml is an initial architecture seed. It is a planning artefact, not proof of implementation.

## 2. Use-case hierarchy

Vehicle platform → Domain → Capability → Use case → Scenario → Requirement → Interface → Model/runtime → Test/evidence.

Example:

- Vehicle platform: battery electric vehicle.
- Domain: energy and thermal.
- Capability: predictive charging and thermal preconditioning.
- Use case: prepare battery temperature before a planned fast-charge stop.
- Scenario: cold-weather highway trip with estimated arrival and charger availability.
- Requirements: prediction accuracy, energy budget, driver consent, thermal limits, offline fallback.
- Interface: battery state, ambient temperature, route intent, charge target and approved preconditioning request.
- Model/runtime: temperature prediction and energy optimiser.
- Evidence: simulation, HIL, vehicle test, thermal limits, user study and update regression.

## 3. Standard use-case template

Every use case should define:

| Field | Required information |
|---|---|
| ID and title | Stable ID, concise title, revision and status |
| Stakeholders | Driver, passenger, operator, technician, OEM, infrastructure |
| User problem | The problem to solve and current baseline |
| Goal / value | Desired outcome and measurable value metric |
| Trigger | User event, vehicle state, schedule, fault or external event |
| Preconditions | ODD, vehicle state, permissions, data and software baseline |
| Inputs | Data contract, source, units, timestamps, validity and privacy |
| AI capability | Perception, estimation, prediction, optimisation, language or agent |
| Decision logic | Main flow, candidate outcomes and arbitration rules |
| Outputs | Advisory, explanation, service request, event or state change |
| Authority class | Read-only, advisory, convenience, sensitive, mode request, safety-related |
| Human interaction | Inform, recommend, confirm, override, handover or technician validation |
| Failure handling | Missing data, model fault, low confidence, connectivity loss, rejected request |
| Placement | Endpoint, zone, domain, central HPC, mobile or cloud |
| Security/privacy | Identity, access, consent, data minimisation, retention and threat considerations |
| Verification | Scenarios, metrics, fault injection, evidence and acceptance criteria |
| Dependencies | ECU/service, network, sensors, model, runtime, infrastructure and external systems |
| Maturity | Concept, designed, prototype, integrated, validated, production (evidence required) |

## 4. Use-case prioritisation

Score a use case from 1–5 in each category, with programme-specific weights:

- User value and severity of unmet need.
- Technical feasibility and sensor/data availability.
- Safety and regulatory complexity (higher complexity reduces early priority).
- Compute, power, thermal and connectivity cost.
- Reuse across vehicle variants and domains.
- Verification effort and evidence readiness.
- Business model and lifecycle cost.
- Privacy, cybersecurity and operational risk.

A high numerical score is not approval to implement. Critical safety, regulatory and privacy gates are pass/fail constraints.

## 5. Recommended first vertical slices

1. **Read-only vehicle intelligence:** explain selected vehicle status and diagnostic events using approved data contracts.
2. **Predictive health advisory:** estimate battery/component health and provide evidence-backed maintenance advice.
3. **Energy planning assistant:** coordinate route, weather, battery and charging context; recommend but do not independently command the vehicle.
4. **Cabin task orchestration:** interpret a user goal and coordinate bounded climate/media/navigation services with consent and distraction limits.
5. **Decision gateway demonstrator:** verify allow/limit/advise/confirm/reject/fallback decisions using simulated service requests.

These slices build architecture and test evidence without starting with unrestricted safety-critical vehicle actuation.

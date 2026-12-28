# AIDV Verification, Validation and Evidence Architecture

## 1. Objective

AIDV assurance spans data, models, runtimes, middleware, vehicle services, people and the full vehicle. A model benchmark alone cannot demonstrate system safety, usability or production readiness.

## 2. Verification layers

| Layer | What to verify | Typical methods |
|---|---|---|
| Requirements and use cases | Completeness, traceability, acceptance criteria and assumptions | Reviews, consistency checks, requirements validation |
| Data and context | Provenance, timestamps, units, calibration, quality and privacy | Data validation, schema tests, replay and lineage audit |
| Model | Task performance, robustness, calibration, OOD and bias | Offline test, corner-case sets, subgroup analysis, robustness tests |
| Runtime and accelerator | Operator support, numerical fidelity, memory, latency, power and thermal | Target profiling, stress, precision comparison and fault tests |
| Orchestration | State transitions, scheduling, conflicts, cancellation and resource limits | Unit/integration tests, deterministic replay, concurrency and soak |
| Trust gateway | Identity, policy, allow/limit/reject, expiry, arbitration and audit | Negative tests, abuse cases, fuzzing and fault injection |
| Vehicle integration | Service contracts, network timing, ECU state and diagnostics | SIL, integration bench, HIL and vehicle tests |
| Human interaction | Understanding, distraction, consent, takeover, accessibility and trust calibration | Simulator, human factors study and usability validation |
| OTA and operations | Package integrity, compatibility, staged deployment and rollback | Release rehearsal, interrupted update and recovery testing |
| Fleet/connected system | Backend loss, data rights, V2X trust and network security | Penetration tests, network fault tests and privacy review |

## 3. Test pyramid

~~~mermaid
flowchart BT
  U[Unit tests: contracts, policies, math, model wrappers]
  C[Component tests: models, context, inference runtime]
  I[Integration tests: middleware, services, gateway, agents]
  S[Simulation: scenarios, rare events, environment variation]
  SIL[Software-in-the-loop and replay]
  HIL[Hardware-in-the-loop and fault injection]
  V[Vehicle and human-factors validation]
  R[Release / field monitoring and incident feedback]
  U --> C --> I --> S --> SIL --> HIL --> V --> R
~~~

Do not interpret the pyramid as a single sequential approval. Safety and compliance plans may require evidence at different levels and iterative feedback between them.

## 4. Core metrics

**Model metrics:** precision/recall, task-specific error, calibration, OOD detection, robustness and subgroup performance.

**System metrics:** end-to-end latency, jitter, deadline misses, availability, recovery time, data age, dropped/out-of-order messages and resource utilisation.

**Decision metrics:** unsafe request rejection, false rejection, constraint activation, conflict resolution, stale-input rejection and fallback success.

**Human metrics:** comprehension, distraction, task completion, override, confirmation, trust calibration and accessibility.

**Lifecycle metrics:** reproducibility, signed package rate, compatibility, OTA success, rollback success, drift investigations and issue closure time.

Define units, test conditions, data version, target hardware, software baseline, acceptance threshold and confidence interval for every reported metric.

## 5. Failure-injection catalogue

- Sensor frozen, biased, missing, delayed, duplicated or contradictory.
- Time synchronisation error and stale timestamps.
- Model returns NaN, invalid class, malformed schema or overconfident output.
- Model timeout, process crash, accelerator reset or resource exhaustion.
- AI agent loops, repeats a request or attempts an unregistered capability.
- Simultaneous requests conflict or change priority during execution.
- Driver cancels or overrides at a state transition.
- Gateway, CAN/Ethernet, service discovery or IPC unavailable.
- Central HPC restart, low-voltage transition or thermal throttling.
- Cloud/V2X loss, backend compromise or malformed external content.
- Incompatible model/runtime/OS/driver package.
- Power loss during update and rollback failure.

For every injected fault, document detection, containment, expected vehicle behaviour, time limit, notification and evidence.

## 6. Release evidence bundle

A release candidate should reference:
- Requirement/use-case baseline and change record.
- Hazard analysis and applicable safety work products.
- Threat analysis and cybersecurity work products.
- Dataset manifest and data-governance approval.
- Model card, digest and evaluation report.
- Runtime/hardware compatibility and performance profile.
- Interface and integration test results.
- Simulation/SIL/HIL/vehicle evidence.
- Human-factors validation where relevant.
- SBOM/dependency inventory and package signature.
- OTA compatibility, recovery and rollback evidence.
- Known limitations and operational monitoring plan.

## 7. Standards and regulation context

Potentially relevant frameworks include ISO 26262, ISO 21448, ISO/PAS 8800:2024, ISO/SAE 21434, ISO 24089, UN Regulations 155/156, applicable type-approval rules, SAE driving-automation taxonomy, AUTOSAR and relevant network/diagnostic standards.

Applicability depends on vehicle category, market, feature, architecture and programme. This document does not assert AIDV compliance or replace licensed standards, legal review or the programme safety plan.

References:
- [ISO/PAS 8800:2024 — Road vehicles: Safety and artificial intelligence](https://www.iso.org/standard/83303.html)
- [ISO 21448:2022 — Safety of the intended functionality](https://www.iso.org/standard/77490.html)
- [UK VCA — Cybersecurity and software updating](https://www.vehicle-certification-agency.gov.uk/connected-and-automated-vehicles/cyber-security-and-software-updating/)

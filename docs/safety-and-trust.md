# Safety, Security and Trusted Action

AI in a vehicle operates in a physical environment. A wrong answer in a conversational interface and a wrong command affecting steering, braking, propulsion, thermal management, high-voltage systems or other physical functions do not have equivalent consequences.

**AI-generated intent must pass through a trusted, independently engineered vehicle authority before it can influence physical action.**

This document is an architecture principle, not a safety case, threat analysis, certification or regulatory compliance statement.

## 1. Separate intelligence from authority

```mermaid
flowchart TD
  S["Vehicle and environment data"] --> M["AI model / agent"]
  M --> R["Proposed goal or command request"]
  R --> V["Input and state validation"]
  V --> P["Permission and policy checks"]
  P --> C["Independent constraints / supervisor"]
  C --> A["Arbitration and command shaping"]
  A --> F["Existing real-time vehicle function"]
  F --> X["Actuator / physical response"]
  F --> FB["Feedback, diagnostics and monitoring"]
  FB --> S
  C -->|Reject / limit| D["Reject, degrade or safe fallback"]
```

The model/agent should not own the final permission decision for its own request. The receiving vehicle function must retain its own constraints and authority.

## 2. Action classes

| Class | Example | Default architecture treatment |
|---|---|---|
| Informational | Explain a warning, summarise vehicle status | Read-only, source-aware and privacy-controlled |
| Advisory | Suggest a charging stop or maintenance check | Present recommendation; user/system decides |
| Comfort preference | Suggest cabin temperature or seat profile | Bounded API, user profile/consent and vehicle-state preconditions |
| Non-safety service orchestration | Prepare navigation, manage media, request approved remote service | Allowlisted capabilities, authentication, rate limiting and audit |
| Vehicle mode or energy request | Request an operating mode or energy strategy | Explicit service contract, independent validation and arbitration |
| Safety-related physical control | Steering, braking, propulsion torque, restraint or other safety-related actuation | Must remain under a programme-engineered safety architecture; AI must not bypass validated control and supervision |

An application may classify its own functions more conservatively. This table is not a safety integrity classification.

## 3. Command contract

A request crossing the AI-to-vehicle boundary should specify:

- Caller identity, model/agent ID and software version.
- Requested capability and operation.
- Typed parameter, unit, range and allowed enumerations.
- Current operating mode and required preconditions.
- Data provenance, timestamp, freshness and validity.
- Deadline, expiry, priority and cancellation semantics.
- User authorisation or consent where required.
- Request ID, reason/context and audit metadata.

The vehicle function must reject malformed, stale, unauthorised, out-of-range or context-incompatible requests. A request must not become valid merely because model confidence is high.

## 4. Failure and degraded modes

Explicitly design for:

- Missing, delayed, stale, corrupted or contradictory sensor data.
- Sensor disagreement and calibration drift.
- Out-of-distribution inputs and low-confidence outputs.
- Model timeout, crash, memory fault or accelerator failure.
- Runtime, driver, OS or communication failure.
- Compute overload, thermal throttling and power transition.
- Compromised model/package or unauthorised agent/tool access.
- Lost cloud connectivity or backend unavailability.
- Incompatible model/runtime/software versions after an update.

For each failure, specify detection, containment, notification, degraded behaviour, recovery conditions and test evidence. The safe response depends on the vehicle function; there is no universal fallback.

## 5. Agent capability security

- Expose narrow, typed capabilities rather than unrestricted shell, memory or network access.
- Apply least privilege, identity, authentication and explicit authorisation.
- Separate read-only context access from state-changing operations.
- Require confirmation or a separate policy decision for sensitive operations.
- Validate arguments on both agent and vehicle-service sides.
- Apply rate limits, deadlines, replay protection and resource quotas.
- Log decisions and command outcomes without retaining unnecessary personal data.
- Treat retrieved content, tool output and user-provided text as untrusted inputs.
- Do not let prompt instructions override the vehicle's technical control policy.

## 6. Mixed-criticality and fault containment

AIDV designs should identify:

- Which workloads are safety-related, safety-supporting or non-safety.
- Which compute partition, ECU or controller hosts each workload.
- Shared CPU, memory, accelerator, network and power resources.
- Scheduling and timing interference risks.
- IPC/network boundaries and access-control enforcement.
- Reset, restart and fault-containment domains.
- Independent monitoring and safe-state/recovery strategy.

Centralised compute can provide shared context and resource efficiency, but it does not remove the need for isolation, local control and independent failure management.

## 7. Security and lifecycle

Consider applicable requirements and practices for:

- Secure boot and verified software start-up.
- Authenticated software and model packages.
- Signed manifests, protected keys and trust-chain management.
- Secure diagnostics and controlled calibration/programming access.
- Network segmentation, gateway filtering and service authorisation.
- Vulnerability response, SBOM/dependency inventory and patch management.
- OTA preconditions, installation recovery and rollback.
- Privacy, consent, data minimisation, retention and deletion.
- Incident response and forensic evidence handling.

## 8. Standards and assurance references

Select applicable editions and scope with responsible engineering and compliance teams. Potentially relevant ecosystems include:

- ISO 26262 — Road vehicles functional safety.
- ISO 21448 — Safety of the intended functionality (SOTIF).
- ISO/PAS 8800:2024 — Road vehicles: Safety and artificial intelligence, addressing risks from AI elements used in safety-related E/E systems.
- ISO/SAE 21434 — Road vehicles cybersecurity engineering.
- ISO 24089 — Road vehicles software update engineering.
- UN Regulations 155 and 156 — vehicle cybersecurity and software-update management in applicable markets and vehicle categories.
- ISO 14229 — Unified diagnostic services.
- ISO 13400 — Diagnostic communication over Internet Protocol.
- UNECE regulations and national/regional rules applicable to the vehicle market.
- AUTOSAR, ASAM, IEEE and relevant network/middleware specifications.

Listing a standard does not imply AIDV complies with it. A programme must determine applicability, requirements, work products and evidence.

## 9. Review checklist

1. What exact vehicle function can it influence?
2. What is the AI model's intended operational envelope and prohibited use?
3. Is the proposed action advisory, comfort-related, service orchestration or safety-related?
4. Who makes the final permission and constraint decision?
5. Can the AI path be isolated without losing required deterministic control?
6. What happens when model confidence is wrong or input data is stale?
7. What are timing/resource budgets and worst-case behaviour?
8. What is the safe or degraded response for each relevant failure?
9. How are identity, permissions, packages, data and logs protected?
10. What test evidence supports the claim?

## Further reading

- [NXP — Turning AI intelligence into trusted physical action](https://www.nxp.com/company/about-nxp/smarter-world-blog/BL-AI-DEFINED-VEHICLE-TRUSTED-ACTION)
- [ITU-T X.1381 — Security guidelines for Ethernet-based in-vehicle networks](https://www.itu.int/rec/T-REC-X.1381)
- [AUTOSAR](https://www.autosar.org/)
- [UNECE WP.29](https://unece.org/transport/vehicle-regulations)

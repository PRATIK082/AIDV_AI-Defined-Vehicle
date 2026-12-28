# AIDV Reference Architecture

This is a conceptual reference pattern for integrating AI workloads into a software-defined vehicle. It is not a mandated topology. Partitioning depends on vehicle requirements, compute capacity, timing, safety concept, cybersecurity, cost and platform constraints.

## 1. Goals

- Vehicle-wide context without requiring every function to run centrally.
- Local inference close to sensors and functions where latency, bandwidth or privacy favour local execution.
- Reusable model packages where hardware and runtime compatibility permit.
- Controlled access to vehicle data and capabilities.
- Deterministic execution and independent fallback for safety-related control.
- Traceability from use-case intent to data, model, runtime, deployment and verification.

## 2. Logical layers

| Layer | Responsibility | Typical artefacts |
|---|---|---|
| Physical vehicle | Sensors, actuators, ECUs, zonal controllers, central compute, power and networks | Hardware topology, I/O map, power states, fault containment |
| Signal and event access | Normalise signal, event, service and diagnostic access | Signal catalogue, service interface, timestamps, validity, units |
| Context and data fabric | Synchronise, validate, filter and combine vehicle/environment/cabin context | Context schema, feature pipeline, event store, data contracts |
| AI capabilities | Perception, fusion, prediction, anomaly detection, language/multimodal reasoning | Model cards, datasets, model artefacts, confidence and uncertainty |
| Orchestration and agents | Coordinate models and approved services for bounded goals | Agent policy, task graph, capability registry, tool contract |
| Trust and action governance | Enforce permissions, operating modes, invariants, plausibility, timing and arbitration | Safety constraints, allowlists, monitors, command validation |
| Vehicle execution | Send authorised requests to established vehicle functions and controllers | Service request, command contract, ECU allocation, fallback |
| AI operations | Train, test, package, sign, deploy, monitor, rollback and retire models | Model registry, release manifest, evidence, telemetry policy |

## 3. End-to-end data-to-action flow

```mermaid
flowchart LR
  subgraph P["Physical vehicle"]
    S["Sensors / signals"]
    E["ECUs / zonal I/O"]
    A["Actuators"]
  end
  subgraph D["Data and context"]
    I["Ingestion and time sync"]
    V["Validity / quality checks"]
    C["Vehicle context model"]
  end
  subgraph AI["AI capability plane"]
    M["Perception / fusion"]
    PR["Prediction"]
    AG["Reasoning / bounded agent"]
  end
  subgraph G["Trusted control boundary"]
    POL["Policy and permissions"]
    SUP["Independent supervisor"]
    ARB["Arbitration / command validation"]
  end
  S --> I
  E --> I
  I --> V --> C --> M --> PR --> AG
  AG --> POL --> SUP --> ARB
  ARB -->|"authorised request"| E --> A
  E -->|"feedback and status"| I
```

The diagram is conceptual. Real deployments can distribute ingestion, inference, supervision and execution across multiple ECUs and compute nodes.

## 4. Trust boundary

Treat model outputs as proposals, not trusted commands. The AI-to-vehicle boundary should be explicit and typed.

A command request should carry, at minimum:

- Requesting application/model/agent identity and version.
- Target capability and operation identifier.
- Requested value or bounded goal, with units and range.
- Vehicle state and operating-mode preconditions.
- Source data timestamps and validity window.
- Confidence or uncertainty fields where meaningful.
- Expiry/deadline and request priority.
- Correlation ID and audit/event reference.

The receiving vehicle function must independently check its own constraints. An agent must not acquire additional authority merely because it can call a tool or service.

## 5. Workload placement

| Placement | Good candidates | Key constraints |
|---|---|---|
| Smart sensor / endpoint | Compact detection, sensor health, local anomaly | Tight memory and power; local failure handling |
| Zonal compute | Zone context, local health, distributed I/O inference | Zone boundaries, deterministic communication and isolation |
| Domain compute | ADAS perception, cockpit AI, chassis estimation, thermal/energy intelligence | Domain data access, accelerator resources, mixed criticality |
| Central HPC | Cross-domain fusion, multimodal reasoning, orchestration, shared models | Scheduling, resource arbitration, fault containment and security |
| Cloud / backend | Training, fleet analytics, data selection, model registry and release management | Connectivity, privacy, sovereign data and offline vehicle behaviour |

A central computer does not mean centralising every control loop. Keep sensing and actuator execution near physical functions where appropriate, and place intelligence where the needed context, compute and authority are available.

## 6. AI workload taxonomy

| Workload | Input | Output | Example vehicle use |
|---|---|---|---|
| Computer vision | Camera/image/video | Objects, lanes, segmentation, attributes | ADAS, parking, cabin sensing |
| Radar/lidar perception | Point clouds/radar detections | Object tracks, occupancy, motion | Surround perception |
| Sensor fusion | Time-aligned multi-sensor data | Fused tracks and confidence | ADAS, chassis context |
| Time-series inference | Vehicle signals and history | State estimate, anomaly score, prediction | Predictive maintenance, battery/thermal health |
| Virtual sensing | Existing signals and context | Estimated non-directly measured quantity | Wear/health/energy estimation |
| Optimisation | Constraints, state, cost function | Bounded setpoint or recommendation | Energy and thermal management |
| Language/multimodal | Speech, text, images and context | Intent, explanation, response | Cockpit assistant and support |
| Agentic orchestration | User goal and approved capability catalogue | Ordered service requests | Cabin setup, service coordination |
| Diagnostics assistance | DTCs, event history, test data | Ranked hypotheses and next diagnostic step | Technician support |

## 7. Interface and data-contract rules

Every AI input/output interface should define:

1. Identifier, owner, version and lifecycle state.
2. Units, type, range, precision, coordinate frame and enumerations.
3. Timestamp source, clock domain, freshness and synchronisation tolerance.
4. Validity, quality, missing-data and stale-data representation.
5. Rate, burst behaviour, latency budget and data-loss policy.
6. Security classification, access rights, retention and privacy constraints.
7. Consumer compatibility and schema-evolution policy.
8. Required verification, fault injection and negative test cases.

Avoid using a model's private tensor layout as a stable vehicle interface. Put a versioned, typed contract between the model and the vehicle platform.

## 8. Model execution profile

Record model ID, version, digest and provenance; intended function and operational design domain; input/output schema IDs; supported precision, operators, shapes and dynamic dimensions; runtime, execution provider, accelerator and driver requirements; memory, latency, throughput, power and thermal budgets; confidence and out-of-distribution handling; startup, warm-up, timeout and cancellation behaviour; health checks, fallback, rollback and verification evidence.

## 9. Traceability

Use stable identifiers to connect:

VehicleNeed → UseCase → Function → DataContract → Dataset → ModelVersion → RuntimeProfile → VehicleService → SafetyConstraint → TestEvidence → Release.

Each relationship should be reviewable. Do not claim end-to-end traceability until the linked records and validation tools exist.

## 10. Expanded architecture views

The following documents elaborate the system-level design:
- [Vehicle intelligence architecture](vehicle-intelligence-architecture.md)
- [Decision orchestration and multi-model decisions](decision-orchestration.md)
- [Human–vehicle collaboration](human-vehicle-collaboration.md)
- [Industry evolution and technology value](industry-evolution-and-value.md)
- [Use-case engineering method](use-case-engineering.md)
- [Verification and evidence architecture](verification-and-evidence.md)

## 11. Design review checklist

- Is the workload local, zonal, domain, central or cloud, and why?
- What context is needed, and who is allowed to access it?
- What is the worst-case end-to-end latency and jitter budget?
- What happens with stale, missing, corrupted or contradictory data?
- What is the model's operational envelope and out-of-distribution strategy?
- Can the model propose physical action? What independent gate authorises it?
- What deterministic fallback is available?
- How are compute, memory, power and thermal budgets enforced?
- How are model versions, datasets, runtime dependencies and signatures tracked?
- How is the feature verified across variants, faults and updates?

## Further reading

- [NXP — AI-Defined Vehicle: trusted physical action](https://www.nxp.com/company/about-nxp/smarter-world-blog/BL-AI-DEFINED-VEHICLE-TRUSTED-ACTION)
- [Qualcomm — AI-defined vehicle architecture and agents](https://www.qualcomm.com/news/onq/2026/01/from-software-defined-to-ai-defined-vehicle-snapdragon-chassis-agents)
- [OpenSDV](https://github.com/PRATIK082/OpenSDV) for vehicle/domain/ECU/software architecture context.

# AIDV System-Level Vehicle Intelligence Architecture

## 1. Purpose and system boundary

AIDV defines how a vehicle can combine human intent, physical sensors, vehicle signals, specialist AI models, context services, agent orchestration, trusted policy enforcement and existing vehicle controllers.

The architecture is applicable as a reference for passenger vehicles, commercial vehicles, off-highway platforms and future mobility systems. The actual deployment must be tailored to vehicle category, domain topology, market, ODD, safety concept and compute budget.

### System boundary

**Inside vehicle:** sensors, ECUs, zonal/domain controllers, vehicle networks, central compute, AI runtimes, local data/context services, HMI and trusted command gateways.

**Connected boundary:** cloud services, fleet backend, maps, charging/energy services, infrastructure, V2X peers, mobile devices and authorised service tools.

**Human boundary:** driver, passenger, fleet operator, technician, remote support and emergency responder. Each role has different permissions, information needs and ability to intervene.

## 2. Reference architecture planes

| Plane | Primary responsibility | Core components |
|---|---|---|
| Physical and I/O plane | Observe the physical vehicle and operate physical devices | Cameras, radar, lidar, ultrasonics, IMU, GNSS, wheel sensors, battery sensors, microphones, actuators, ECU I/O |
| Vehicle network plane | Carry signals, events, services and diagnostics | CAN/CAN FD, LIN, Automotive Ethernet, TSN profiles, gateways, SOME/IP, DDS, UDS/DoIP |
| Data and context plane | Convert raw data into trusted, time-aligned vehicle context | Signal abstraction, time sync, data quality, feature pipelines, event streams, state estimation, context graph |
| AI capability plane | Interpret, estimate and forecast | Vision, radar/lidar perception, sensor fusion, time-series, anomaly detection, language/multimodal, optimisation models |
| Planning and orchestration plane | Transform goals into candidate actions | Intent understanding, task planner, specialist orchestrator, rule engine, optimisation, agent runtime |
| Trust and authority plane | Decide what can be acted upon | Identity, capability registry, policy engine, ODD checks, safety monitor, command arbiter, rate limiting, audit |
| Vehicle execution plane | Perform authorised actions through existing functions | Vehicle service interfaces, command gateway, ECU functions, deterministic controllers, actuator feedback |
| Human interaction plane | Keep humans informed, involved and in control where required | Voice, display, tactile controls, alerts, consent, confirmations, override, accessibility |
| Lifecycle and operations plane | Govern software, models and fleet evolution | Dataset governance, model registry, signing, OTA, telemetry, monitoring, drift review, incident and rollback |
| Engineering assurance plane | Demonstrate the system meets its intended requirements | Requirements, hazard analysis, threat analysis, simulation, SIL, HIL, vehicle testing, release evidence |

## 3. Logical end-to-end architecture

~~~mermaid
flowchart TB
  H[Human: driver / passenger / operator / technician]
  ENV[External world: road / weather / traffic / infrastructure]
  subgraph VEH["Vehicle physical and network plane"]
    S[Physical sensors and vehicle signals]
    Z[Zonal / domain controllers and gateways]
    ECU[Existing ECU functions and local control]
    ACT[Actuators and physical response]
    S --> Z
    Z --> ECU --> ACT
    ACT --> S
  end
  subgraph DATA["Data and context plane"]
    ING[Ingestion, time synchronisation and identity]
    QUAL[Validity, plausibility, quality and freshness]
    CTX[Vehicle context model / digital state]
    ING --> QUAL --> CTX
  end
  subgraph INTEL["Vehicle intelligence plane"]
    PER[Perception and multimodal fusion]
    EST[State estimation and virtual sensing]
    PRED[Prediction, risk and health models]
    PLAN[Planning, optimisation and specialist agents]
    PER --> EST --> PRED --> PLAN
  end
  subgraph TRUST["Trusted decision and authority plane"]
    INTENT[Goal and intent normalisation]
    CAP[Capability and permission check]
    ODD[Operating mode / ODD / policy constraints]
    SAFE[Independent monitors and invariants]
    ARB[Priority arbitration and command shaping]
    INTENT --> CAP --> ODD --> SAFE --> ARB
  end
  subgraph OPS["Operations and engineering"]
    REG[Model registry, signed packages and compatibility]
    OBS[Health, audit, incident and drift monitoring]
    VER[Simulation / SIL / HIL / vehicle evidence]
    REG --> OBS
    VER --> REG
  end
  S --> ING
  Z --> ING
  CTX --> PER
  CTX --> PLAN
  PLAN --> INTENT
  H --> INTENT
  H <--> UI[HMI, explanation, consent and override]
  UI <--> INTENT
  ARB -->|bounded authorised request| ECU
  ECU -->|status and feedback| ING
  ENV --> S
  ENV <--> V2X[Optional connected infrastructure / cloud]
  V2X <--> ING
  REG --> PER
  REG --> PLAN
  OBS --> REG
~~~

This is a logical view. It does not prescribe a single ECU topology or require all components to execute on one computer. The diagram deliberately shows an authority boundary before physical actuation.

## 4. Physical compute topology

A production AIDV is expected to be heterogeneous:

- Smart sensors and local endpoints perform limited preprocessing or compact inference where practical.
- Zonal controllers aggregate I/O, provide local context and host suitable local functions.
- Domain controllers or central HPC host resource-intensive workloads and cross-domain intelligence.
- Safety-related controllers retain their validated real-time execution responsibilities.
- Cloud and fleet systems support training, analytics and controlled package distribution, not essential real-time vehicle control.

### Placement decision

Choose the lowest-cost compute location that satisfies context, latency, bandwidth, power, thermal, safety, security and lifecycle needs. Do not move a workload to the central HPC merely because the HPC exists.

| Placement factor | Prefer local/edge when | Prefer central when |
|---|---|---|
| Latency | Immediate local response is needed | Decision needs cross-domain context and the deadline permits transfer |
| Data movement | Source data is large or privacy-sensitive | Multiple domains need a shared representation |
| Compute | Compact model and local accelerator are sufficient | Multi-modal model or portfolio exceeds local capacity |
| Fault containment | Local independence is valuable | Shared orchestration is acceptable with isolation and recovery |
| Power/thermal | Local endpoint has adequate budget | Central thermal/power envelope is better managed centrally |
| Availability | Function must survive central link or HPC failure | Central service can degrade gracefully or has redundancy |

## 5. Intelligence components

AIDV should use a model portfolio, not assume one monolithic model.

| Component | Typical role | Output contract |
|---|---|---|
| Perception models | Detect and classify road users, signs, lanes, obstacles, cabin state | Object/scene hypotheses with timestamp, frame and confidence/uncertainty |
| Sensor-fusion models | Combine camera, radar, lidar, IMU and vehicle signals | Fused tracks/state with source provenance and quality |
| State-estimation models | Estimate vehicle, battery, tyre, thermal or occupant states | Typed estimate, uncertainty and validity interval |
| Prediction models | Forecast trajectories, degradation, energy, intent or risk | Time-indexed hypotheses and calibrated uncertainty |
| Optimisation models | Solve energy, charging, thermal, route or comfort trade-offs | Bounded recommendations with constraints/objective metadata |
| Language/multimodal models | Interpret human requests and explain system information | Structured intent or user-facing explanation, never raw actuator authority |
| Specialist agents | Coordinate approved domain services and multi-step tasks | Task graph and typed capability requests |
| Rule/constraint engines | Enforce deterministic policy, legal/ODD constraints and invariants | Pass, limit, reject or require human decision |

Every model must declare intended use, prohibited use, domain/ODD, input schema, output schema, runtime profile, resource envelope, uncertainty meaning, failure response and evidence.

## 6. Vehicle domains and capability map

| Domain | AIDV intelligence opportunities | Authoritative execution owner |
|---|---|---|
| ADAS / automated driving | Scene understanding, trajectory prediction, risk estimation, manoeuvre proposal | Programme-specific ADAS/AD control and safety architecture |
| Chassis | Road friction estimation, tyre/brake health, vehicle-state prediction | Validated chassis/brake/steering controllers |
| Powertrain / propulsion | Demand prediction, efficiency advice, thermal prediction | Powertrain controller and safety-related torque/energy functions |
| Battery / HV / charging | State estimation, degradation prediction, charging/thermal optimisation | BMS, HV safety and charging control |
| Body / comfort | Occupant context, cabin preferences, predictive conditioning | Body controller and approved comfort services |
| Cockpit / HMI | Natural interaction, context-aware explanation, accessibility | HMI application with driver-distraction and UX constraints |
| Diagnostics / service | DTC correlation, symptom ranking, test suggestion | Diagnostic service process and technician judgement |
| Connectivity / V2X | Road/infrastructure context, connected hazard information | Vehicle policy, gateway and validated function |
| Fleet / operations | Health trends, usage insights, maintenance planning | Fleet operations and approved service workflows |
| Security | Anomaly detection and risk prioritisation | Security monitoring and authorised response workflow |

## 7. Design principles

1. **Context before intelligence:** raw signals need timestamps, units, validity, calibration and provenance.
2. **Specialist before universal:** use the smallest model that solves the task and can be validated.
3. **Proposal is not permission:** all state-changing requests pass through a separate authority boundary.
4. **Deterministic where needed:** preserve deterministic control and bounded execution in safety-related paths.
5. **Human agency:** explain, obtain consent, support override and do not obscure responsibility.
6. **Offline resilience:** essential behaviour must not rely on cloud connectivity.
7. **Degrade by design:** define safe or acceptable reduced modes for every critical dependency.
8. **Evidence over claims:** connect requirements, datasets, models, runtime, software baseline and test results.
9. **Platform neutrality:** describe logical services separately from vendor hardware, OS and proprietary middleware.
10. **Lifecycle integrity:** models are versioned, signed, compatible and rollback-capable software artefacts.

## 8. Traceability chain

VehicleNeed → StakeholderGoal → UseCase → VehicleFunction → Hazard/Threat → DataContract → Dataset → ModelCard → RuntimeProfile → CapabilityContract → DecisionPolicy → VehicleService → TestScenario → Evidence → Release.

A link in this chain is a required artefact, not a claim that all tooling is already implemented in this repository.

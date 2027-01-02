# AIDV — AI-Defined Vehicle

<p align="center">
  <img src="assets/aidv-hero.svg" alt="AIDV — AI-Defined Vehicle architecture" width="100%">
</p>

<p align="center">
  <strong>Vehicle intelligence. Connected models. Trusted physical action.</strong>
</p>

<p align="center">
  <em>From sensors and vehicle context to edge AI, model orchestration, governed decisions and real-world behaviour.</em>
</p>

**AIDV (AI-Defined Vehicle)** is an open automotive architecture and research initiative exploring how AI models, agentic software, edge inference, vehicle data, communication protocols and trusted control systems can be engineered as one coherent vehicle platform.

AIDV explores the transition from a vehicle whose features are primarily defined by software to one whose experiences and capabilities are increasingly shaped by models and data—while preserving the deterministic, safety-related control foundations required by a physical vehicle.

> **Core principle:** AI can perceive, interpret, predict, plan and recommend. The vehicle platform must independently validate, authorize, arbitrate and execute any action that can affect physical behaviour.

This repository is a research and engineering foundation. It is not a production vehicle implementation, OEM-approved architecture, safety case, certified model, or substitute for programme-specific engineering evidence.

---

## AIDV and OpenSDV

AIDV and [OpenSDV](https://github.com/PRATIK082/OpenSDV) are complementary projects with distinct responsibilities.

| Project | Primary question | Engineering focus |
|---|---|---|
| **OpenSDV — Open Software-Defined Vehicle** | What is the vehicle, how is it decomposed, and how do its systems and software connect? | Vehicle architecture, domains, systems, features, ECUs, software components, networks, requirements, diagnostics and verification |
| **AIDV — AI-Defined Vehicle** | How does intelligence become a vehicle-level capability, and how is it kept trusted? | AI workloads, models, agents, data/context pipelines, edge inference, model lifecycle, AI-to-vehicle interfaces, runtime governance and trusted action |

OpenSDV provides the vehicle and software architecture context. AIDV adds the intelligence architecture, model lifecycle and controlled connection between AI-generated intent and vehicle functions.

## What AIDV covers

| Engineering layer | Scope |
|---|---|
| **Vehicle context and data** | Vehicle signals, sensor streams, camera/radar/lidar data, cabin context, diagnostics, energy, thermal, motion and environmental data |
| **AI perception and understanding** | Object and scene perception, sensor fusion, occupant/context awareness, anomaly detection and virtual sensing |
| **Prediction and planning** | Driver/occupant intent, road and motion prediction, energy/thermal optimisation, route/context reasoning and bounded planning |
| **Models and agents** | Computer vision, time-series models, classifiers, regressors, language/multimodal models, specialist models and constrained agents |
| **Edge AI compute** | CPU, GPU, NPU, DSP, safety-island and heterogeneous compute; zonal, domain and central vehicle deployment |
| **Model runtime and portability** | Model formats, compilers, execution providers, quantisation, profiling, hardware abstraction and deployment packages |
| **Vehicle service integration** | Signals, services, typed capability APIs, middleware, vehicle abstraction, event/data contracts and state synchronisation |
| **Communication protocols** | CAN/CAN FD, LIN, Automotive Ethernet, SOME/IP, DDS, UDS, DoIP, XCP, V2X and vehicle-cloud protocols |
| **Trust and action governance** | Permission boundaries, safety supervision, command validation, arbitration, degraded modes, deterministic fallback and audit |
| **AI operations lifecycle** | Dataset governance, training, evaluation, release, OTA deployment, monitoring, rollback and model retirement |

## The AIDV reference architecture

<p align="center">
  <img src="assets/aidv-reference-architecture.svg" alt="AIDV reference architecture from vehicle data to trusted actuation" width="100%">
</p>

The architecture separates **intelligence** from **authority to control**:

1. **Sense:** vehicle, environment and cabin sensors produce measurements and events.
2. **Understand:** perception, fusion and state estimation create a contextual representation.
3. **Predict:** specialist models estimate intent, future states, faults, risk and expected outcomes.
4. **Reason and plan:** model-assisted planners and agents propose bounded goals or actions.
5. **Govern:** a trusted vehicle layer checks freshness, permissions, invariants, safety constraints, operating mode and arbitration.
6. **Execute:** existing real-time controllers and actuator ECUs carry out authorised commands.
7. **Observe:** the vehicle monitors results, health, model confidence, faults and operational limits.

AI must not bypass the trusted action boundary to write arbitrary actuator commands. Safety-related control paths require their own validated timing, fault handling, diagnostics and independent fallback strategy.

## AI workload placement

Not every model belongs in the same compute location.

| Placement | Appropriate workload patterns | Architectural considerations |
|---|---|---|
| **Sensor / smart edge node** | Local object detection, signal anomaly detection, motor/actuator health, simple virtual sensing | Low latency, limited memory/power, local data and constrained model size |
| **Zonal controller** | Local sensor fusion, local health monitoring, power/thermal inference and zone coordination | I/O proximity, deterministic data paths, zone-level context and isolation |
| **Domain controller** | ADAS perception, body/comfort intelligence, chassis estimation, cockpit experiences | Domain-specific data, accelerators, mixed criticality and software partitioning |
| **Central vehicle computer / HPC** | Cross-domain reasoning, multimodal context, model orchestration, fleet-independent vehicle intelligence | Vehicle-wide context, resource arbitration, isolation, scheduling and high-performance compute |
| **Mobile / cloud / fleet** | Training, offline evaluation, fleet analytics, large-scale data processing, model registry and controlled distribution | Connectivity is not guaranteed; keep essential vehicle behaviour available offline |

A central computer does not mean centralising every control loop. Keep sensing and actuator execution near the physical functions where appropriate, and place intelligence where the needed context, compute and authority are available.

## Vehicle communication protocols and AI interoperability

<p align="center">
  <img src="assets/aidv-protocol-landscape.svg" alt="AIDV communication protocol and AI interoperability landscape" width="100%">
</p>

Protocols should be selected according to timing, safety, bandwidth, topology, fault model, security, lifecycle and deployment context.

| Category | Technologies / examples | Role in an AIDV |
|---|---|---|
| **Low-level in-vehicle networks** | CAN, CAN FD, CAN XL, LIN; FlexRay in applicable legacy/platform contexts | ECU coordination, body/chassis/powertrain signals and local device communication |
| **High-bandwidth vehicle backbone** | Automotive Ethernet, IEEE 802.1 TSN where applicable | Cameras/sensors, zonal-to-central links, compute, diagnostics and data transport |
| **Service-oriented communication** | SOME/IP, service discovery, DDS | Service interfaces, publish/subscribe and distributed data exchange between vehicle applications |
| **Diagnostics and measurement** | UDS (ISO 14229), DoIP (ISO 13400), XCP (ASAM) | Diagnostics, programming, ECU measurement and calibration |
| **Vehicle-to-everything** | C-V2X, ITS-G5 / DSRC, regional ITS profiles | Vehicle-to-vehicle, infrastructure and road-user communications where deployed |
| **Vehicle-to-cloud / backend** | HTTPS/TLS, MQTT, gRPC, WebSocket | Fleet telemetry, remote services, data pipelines, model distribution and service connectivity |
| **Robotics / autonomy middleware** | ROS 2 with DDS-based middleware, where suitable | Research, simulation, robotics integration and selected distributed application environments |
| **AI model interchange** | ONNX and other framework/device formats | Representing and transferring model graphs between compatible tooling and runtimes |
| **Inference runtimes / accelerators** | ONNX Runtime, TensorRT, LiteRT/TFLite, ExecuTorch, OpenVINO and vendor SDKs | Executing models on CPU, GPU, NPU, DSP or other target hardware |
| **Agent / tool integration** | Typed internal APIs, service contracts; MCP for development/tool ecosystems where useful | Connecting agents to approved capabilities; not a replacement for in-vehicle network or real-time control protocols |

**Important distinctions**

- CAN, Ethernet, SOME/IP, DDS, UDS and MQTT are communication technologies at different layers and for different use cases.
- ONNX is a model representation/interchange format, not a vehicle communication protocol.
- An inference runtime executes a model; it does not define the vehicle's network protocol.
- MCP is an AI tool-integration protocol; it is not a deterministic in-vehicle bus and should not be placed on a safety-critical actuator loop.
- ROS 2/DDS may be useful in research, simulation and robotics contexts, but its presence does not automatically make it the production vehicle interface.
- The presence of a protocol in this list does not imply that it is suitable or mandatory for every vehicle programme.

See [Protocol and interoperability guide](docs/protocols-and-interoperability.md) for a more detailed classification and selection checklist.

## Model engineering and deployment lifecycle

<p align="center">
  <img src="assets/aidv-model-lifecycle.svg" alt="AI model development, validation, vehicle deployment and feedback lifecycle" width="100%">
</p>

A model is an engineered artefact—not just a weight file. AIDV proposes a traceable lifecycle:

1. Define the intended function, operational design domain, users, hazards and measurable acceptance criteria.
2. Acquire and govern datasets with provenance, consent/rights, quality labels, privacy and retention controls.
3. Train and evaluate models with documented code, configuration, dataset and experiment versions.
4. Export to a target interchange/deployment representation and validate operators, shapes, precision and runtime compatibility.
5. Profile on target hardware for latency, memory, throughput, power and thermal behaviour.
6. Validate functional performance, robustness, corner cases, out-of-distribution behaviour, uncertainty and failure responses.
7. Integrate behind typed vehicle interfaces and a governed action boundary.
8. Release through signed, versioned and traceable deployment packages with compatibility and rollback plans.
9. Monitor operational health and investigate issues using privacy-aware, policy-controlled data collection.
10. Retrain, revalidate, replace or retire models under change control.

Passing a model-format checker is not proof of accuracy, safety, target-runtime compatibility or production readiness. Runtime/operator support and hardware behaviour must be verified on the intended target.

## Example AI-enabled vehicle capabilities

- Predictive maintenance and component-health inference.
- Battery, charging, energy and thermal optimisation.
- Cabin and occupant context awareness.
- Driver assistance, perception and scene understanding.
- Sensor fusion and virtual sensing.
- Road condition and vehicle-dynamics estimation.
- Personalised cockpit and voice interaction.
- Vehicle diagnostics and fault triage assistance.
- Constrained vehicle agents that coordinate approved services.
- Fleet learning loops and privacy-aware model improvement.

These examples are architectural study areas, not a claim that implementations are present in this repository.

## System-level AIDV blueprint

AIDV connects people, vehicle domains, data, specialist intelligence, bounded agents and trusted physical action. It is not a design in which an LLM directly drives actuators.

<p align="center">
  <img src="assets/aidv-system-architecture.svg" alt="AIDV system-level architecture" width="100%">
</p>

### How vehicle decisions work

Multiple models can provide scene understanding, state estimates, prediction and domain expertise. The orchestrator checks their provenance and validity, reconciles disagreement and creates candidate recommendations. A separate authority gateway applies identity, permission, operating-domain, vehicle-state and safety constraints before any approved vehicle service is called.

<p align="center">
  <img src="assets/aidv-decision-engine.svg" alt="AIDV multi-model decision and trusted authority flow" width="100%">
</p>

The decision outcomes are explicit: allow, limit, advise, confirm, defer, reject or fallback. Confidence is not permission. No model can grant itself physical control authority.

### Compute is distributed by need

<p align="center">
  <img src="assets/aidv-compute-topology.svg" alt="AIDV edge, zonal, domain and central compute topology" width="100%">
</p>

Local sensing and real-time actuation remain close to the vehicle functions. Zonal and domain nodes host appropriate edge intelligence. Central compute provides shared context and resource-intensive orchestration. Cloud services support fleet analytics and governed model operations, not immediate safe control.

### Human–vehicle collaboration

<p align="center">
  <img src="assets/aidv-human-collaboration.svg" alt="Human and AIDV role, intent, consent and override architecture" width="100%">
</p>

Drivers, passengers, fleet operators and technicians have different roles and permissions. The system must distinguish preference, consent, confirmation, override and driving handover. See [Human–Vehicle Collaboration](docs/human-vehicle-collaboration.md).

### Past, present and future technology direction

<p align="center">
  <img src="assets/aidv-evolution-and-value.svg" alt="Automotive evolution from distributed ECU to SDV and AIDV" width="100%">
</p>

The industry outlook is documented in [Industry Evolution, Technology Outlook and Value Model](docs/industry-evolution-and-value.md). It separates historical architecture changes, evidence from the current market, plausible future scenarios and programme-specific economic metrics.

### Technology value must be measured

<p align="center">
  <img src="assets/aidv-value-framework.svg" alt="AIDV technology, outcome, lifecycle cost and evidence value framework" width="100%">
</p>

AIDV evaluates technology based on measurable user and operational outcomes, total lifecycle cost, compute/energy impact, safety/security risk and evidence—not marketing labels or model accuracy alone.

### Use-case catalogue and scenarios

The initial [machine-readable catalogue](use-cases/catalogue.yaml) contains 24 proposed use cases across ADAS, chassis, battery/HV, energy, propulsion, vehicle health, service, cockpit, human factors, cybersecurity, lifecycle, fleet and connected mobility. Detailed reference scenarios are available in [scenarios/](scenarios/README.md). These are architecture seeds, not implemented product features.

Start with [Use-Case Engineering](docs/use-case-engineering.md), then select an evidence-bounded vertical slice from the [engineering roadmap](docs/roadmap.md).

## Safety, security and trust principles

- **Authority separation:** AI intent is not actuator authority.
- **Deterministic execution:** preserve validated real-time control paths for safety-related functions.
- **Independent supervision:** enforce limits, permissions, plausibility and state-dependent constraints outside the proposing model.
- **Bounded autonomy:** constrain agents to explicitly authorised capability APIs and allowed operating conditions.
- **Fail-safe / degraded operation:** define loss-of-model, loss-of-sensor, stale-data, low-confidence, timeout and compute-fault behaviour.
- **Mixed-criticality isolation:** keep workloads separated by privilege, resources, timing and fault-containment requirements.
- **Secure lifecycle:** authenticate software and models, protect keys, verify provenance, control access and support rollback.
- **Data governance:** manage privacy, consent, retention, provenance and cross-border data requirements.
- **Evidence-led assurance:** connect requirements, hazards, datasets, model versions, tests, results and release artefacts.

AIDV is not a safety certification or compliance claim. Applicable standards, regulations, assurance methods and safety goals must be selected and assessed for each programme and market.

## Repository structure and roadmap

```text
AIDV_AI-Defined-Vehicle/
├── assets/          # Original, editable SVG architecture diagrams
├── architecture/    # Architecture navigation and deployment views
├── agents/          # Bounded agent and capability design
├── data/            # Vehicle data, context and governance
├── docs/            # System architecture, decisions, safety, lifecycle, industry and roadmap
├── interfaces/      # JSON Schemas for typed context and decision requests
├── models/          # Model portfolio, model cards and deployment profiles
├── runtime/         # Edge inference, accelerators and runtime profiles
├── scenarios/       # Human-readable reference scenarios and failure paths
├── use-cases/       # Machine-readable catalogue and use-case engineering
└── verification/    # Verification strategy, tests and evidence
```

| Area | Purpose |
|---|---|
| `docs/vehicle-intelligence-architecture.md` | Full system-level architecture, planes, domains and deployment |
| `docs/decision-orchestration.md` | Multi-model decision flow, arbitration, authority and pseudocode |
| `docs/human-vehicle-collaboration.md` | Roles, permissions, consent, override and handover |
| `docs/industry-evolution-and-value.md` | Past/current/future outlook, technology trade-offs and value model |
| `docs/use-case-engineering.md` | Standard use-case structure and prioritisation |
| `docs/verification-and-evidence.md` | Test layers, fault injection and release evidence |
| `docs/roadmap.md` | Phased implementation and exit criteria |
| `use-cases/catalogue.yaml` | Initial 24-use-case catalogue |
| `interfaces/` | Versioned machine-readable context and decision contracts |
| `scenarios/` | Example end-to-end behaviour and failure scenarios |
| `assets/` | Architecture and lifecycle diagrams as source-controlled SVGs |

## How to contribute

1. Search the repository and OpenSDV before adding a new concept or diagram.
2. State whether a contribution is a standard, research finding, representative design pattern or proposal.
3. Include source links, edition/date and assumptions for standards-related statements.
4. Separate model format, runtime, transport, middleware and vehicle service contracts.
5. Document intended workload placement, timing, compute budget and data dependencies.
6. Describe the trust boundary and safe failure behaviour for any proposed physical action.
7. Include validation evidence or clearly mark what remains unverified.
8. Avoid confidential OEM, supplier, customer or vehicle-programme material.

## Project status

**Status: expanded architecture and research foundation.** The repository now includes a system-level reference architecture, decision-engine design, human collaboration model, 24 proposed use cases, four example scenarios, typed JSON Schemas, industry/value research, phased roadmap and original SVG diagrams. Runtime code, trained model implementations, production integration adapters, hardware benchmarks and vehicle validation evidence are still future work unless explicitly added.

## References and further reading

The following public sources informed the initial architecture framing. Always consult the latest applicable standard editions and vendor/platform documentation before implementation.

- [NXP — The Road to the AI-Defined Vehicle: Turning Intelligence into Trusted Physical Action (4 Dec 2026)](https://www.nxp.com/company/about-nxp/smarter-world-blog/BL-AI-DEFINED-VEHICLE-TRUSTED-ACTION)
- [Qualcomm — From software-defined to AI-defined: The next revolution in automotive technology (6 Jan 2026)](https://www.qualcomm.com/news/onq/2026/01/from-software-defined-to-ai-defined-vehicle-snapdragon-chassis-agents)
- [Qualcomm — Why the Snapdragon Digital Chassis is your lifeline in the AI-defined vehicle era (19 Mar 2026)](https://www.qualcomm.com/news/onq/2026/03/snapdragon-digital-chassis-ai-defined-vehicles)
- [dSPACE — Bus and networking protocols](https://www.dspace.com/en/inc/home/applicationfields/ind-appl/automotive-industry/communication-system.cfm)
- [ITU-T X.1381 — Security guidelines for Ethernet-based in-vehicle networks](https://www.itu.int/rec/T-REC-X.1381)
- [ONNX — Get started and model interoperability](https://onnx.ai/get-started)
- [OpenSDV — Open Software-Defined Vehicle](https://github.com/PRATIK082/OpenSDV)
- [IEA — Vehicle software and software-defined vehicles, Global EV Outlook 2026 (20 May 2026)](https://www.iea.org/reports/vehicle-software-and-software-defined-vehicles)
- [De Vincenzi, Bodei and Matteucci — When AI takes the wheel: AI-defined vehicles principles and pitfalls (Frontiers, 2 March 2026)](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2026.1770121/full)
- [McKinsey — The automotive software and electronics market through 2035 (6 January 2026)](https://www.mckinsey.com/features/mckinsey-center-for-future-mobility/our-insights/mapping-the-automotive-software-and-electronics-landscape)
- [ISO/PAS 8800:2024 — Road vehicles: Safety and artificial intelligence](https://www.iso.org/standard/83303.html)
- [UK Vehicle Certification Agency — Cybersecurity and software updating (updated 22 May 2026)](https://www.vehicle-certification-agency.gov.uk/connected-and-automated-vehicles/cyber-security-and-software-updating/)


---

**AIDV — AI-Defined Vehicle**  
*Vehicle intelligence. Connected models. Trusted physical action.*


## AI-assisted engineering team

This repository includes a governed AI engineering operating system covering role-based agent delegation, requirements, architecture, implementation, verification, risk review and release preparation.

- [Agent instructions](AGENTS.md)
- [OpenCode configuration](opencode.jsonc)
- [AI engineering team and delivery system](docs/engineering/AI-ENGINEERING-TEAM.md)
- [Agent roster](.opencode/agents/README.md)
- [Reusable skills catalogue](.agents/skills/README.md)

Agent profiles are local workflow definitions, not autonomous GitHub workers. Human review and release approval remain mandatory.


## Vehicle variants, AI compute and semiconductor compatibility

AIDV supports multiple vehicle profiles and variants with explicit AI workload placement. Start with the [vehicle/AI deployment matrix](docs/vehicle-variant-ai-deployment-matrix.md), [AI semiconductor/runtime compatibility guide](docs/ai-semiconductor-runtime-compatibility.md), [variant data model](docs/vehicle-variant-ai-data-model.md), and machine-readable [AI semiconductor catalogue](data/ai-semiconductor-catalog.json).

The intended cascading selectors are vehicle → model year → variant → architecture profile → compute node → semiconductor/board → OS/BSP → accelerator/runtime → model → AI application → action authority. Exact target compatibility and deployment evidence are required.

AI-generated outputs remain requests or recommendations; an independent vehicle-side gateway and deterministic controller retain authority over physical actuation.

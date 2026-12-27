# Protocols and Interoperability Guide

AIDV spans several communication and model-execution layers. First identify what is exchanged, between which endpoints, under what timing and assurance constraints.

A bus, middleware, diagnostic application protocol, cloud messaging protocol, model file format and inference runtime solve different problems.

## 1. Protocol landscape

| Layer / purpose | Examples | Typical endpoint relationship | AIDV relevance | Important caveats |
|---|---|---|---|---|
| ECU field bus | CAN, CAN FD, CAN XL | ECU ↔ ECU / sensor / actuator gateway | Vehicle signals, status and control requests | Bandwidth and payload differ by variant; define bus load, timing and gateway policy |
| Local subnetwork | LIN | Master ↔ simple slave nodes | Low-cost body devices and simple actuators | Not a high-throughput AI data path |
| Time-triggered bus | FlexRay | ECU ↔ ECU | Existing platforms and legacy contexts | Programme-dependent; do not assume it is selected for a new vehicle |
| Automotive Ethernet | IEEE 802.3 automotive PHYs; IEEE 802.1 TSN profiles where selected | ECU, zonal controller and HPC | High-bandwidth sensor, compute, diagnostics and backbone data | Requires topology, VLAN/QoS, timing, security and fault analysis |
| Service-oriented automotive middleware | SOME/IP | Service client ↔ service provider | Service discovery and request/event communication | Application/service contract and deployment profile matter |
| Data-centric middleware | DDS | Distributed publishers ↔ subscribers | High-rate data distribution and autonomy/research integration | QoS, discovery, resource limits and security must be engineered |
| Diagnostics | UDS (ISO 14229) | Tester ↔ ECU | Fault readout, routine control, sessions and programming services | Application protocol; transport depends on selected network/profile |
| Diagnostics over IP | DoIP (ISO 13400) | Diagnostic tester ↔ vehicle/ECU | Transport of diagnostic communication over IP/Ethernet | DoIP is not a substitute for UDS; distinguish network and application layers |
| Measurement/calibration | XCP (ASAM) | Measurement/calibration tool ↔ ECU | Development, measurement and calibration workflows | Access must be controlled; production availability is programme-specific |
| Vehicle-to-everything | C-V2X, ITS-G5 / DSRC, regional ITS profiles | Vehicle ↔ vehicle/infrastructure/road user | Cooperative awareness and infrastructure context | Spectrum, regulatory profile, security and regional deployment vary |
| Vehicle-cloud | HTTPS/TLS, MQTT, gRPC, WebSocket | Vehicle ↔ backend/service | Fleet telemetry, remote services, model metadata and distribution | Connectivity may be unavailable; authentication, buffering and data policy are essential |
| Robotics and research middleware | ROS 2 with DDS-based middleware | Distributed nodes ↔ nodes | Prototyping, simulation, robotics and autonomous stack integration | Do not assume it is the production OEM in-vehicle interface |
| Agent-tool integration | Typed capability APIs; MCP in suitable tool environments | Agent ↔ approved tool/service | Exposing well-scoped services to an agent | Not a vehicle bus, not an ECU transport and not a safety-control protocol |

## 2. Separate the protocol layers

A representative vehicle data path:

- Sensor or ECU produces a signal/event.
- CAN/CAN FD/LIN or Automotive Ethernet carries data across the selected physical/network path.
- SOME/IP or DDS may provide service-oriented or data-centric application communication.
- A vehicle application or AI runtime consumes a normalised, versioned data contract.
- A typed capability contract passes a bounded proposal to a trusted supervisor.
- Existing vehicle control functions validate and execute authorised requests.

Diagnostic workflow is distinct: diagnostic tester → DoIP transport → UDS diagnostic services → ECU.

Cloud workflow is also distinct from deterministic local control: vehicle gateway → TLS-protected IP session → HTTPS/MQTT/gRPC → backend.

## 3. Communication is not model interchange

| Technology | Type | What it does | What it does not do |
|---|---|---|---|
| ONNX | Model representation/interchange format | Represents model graphs, operators, tensor types and metadata for compatible tools/runtimes | Does not transport live vehicle messages or guarantee model accuracy |
| ONNX Runtime | Inference runtime | Executes supported ONNX models using configured execution providers | Does not define CAN/Ethernet service contracts |
| TensorRT / LiteRT / ExecuTorch / OpenVINO / vendor SDK | Inference runtime/toolchain examples | Optimise or execute models on supported target platforms | Are not network communication protocols |
| Quantisation formats | Numeric/model deployment choices | Reduce precision and often memory/compute requirements | Do not automatically preserve accuracy or meet timing on target hardware |
| MCP | Agent-tool integration protocol | Structures interaction between AI applications and tools | Is not a deterministic in-vehicle network or control interface |

The model pipeline and vehicle data pipeline meet at a documented adapter boundary. A model may consume a vector created from CAN-derived signals, Ethernet streams or a service API; that does not mean the model itself speaks CAN, SOME/IP or MQTT.

## 4. Model and runtime portability

A portable model deployment requires compatibility across:

- Model representation version and operator set.
- Input/output tensor shape, type, layout and quantisation.
- Runtime version and supported execution provider.
- CPU/GPU/NPU/DSP instructions and accelerator capabilities.
- Driver, OS, memory and compiler/toolchain constraints.
- Determinism, latency, jitter, resource and thermal budgets.
- Numerical differences, fallback execution paths and post-quantisation accuracy.
- Security and provenance of model package and dependencies.

ONNX provides a common model representation and operator definitions, but a successful structural check does not prove target runtime compatibility or prediction quality. Check the target runtime's supported IR/opset, operators, data types and execution provider, then test on intended hardware.

Reference: [ONNX Get Started](https://onnx.ai/get-started).

## 5. How to choose a protocol

| Decision factor | Questions |
|---|---|
| Endpoint | ECU, zonal controller, HPC, diagnostic tester, cloud service, V2X peer or AI tool? |
| Data type | Signal, event, service request, bulk sensor data, diagnostic command, model package or telemetry? |
| Timing | Periodic rate, deadline, jitter, end-to-end latency and clock synchronisation? |
| Reliability | Delivery guarantee, loss recovery, duplication, ordering and stale-data semantics? |
| Bandwidth | Average/peak throughput, frame/payload size and burst behaviour? |
| Topology | Bus, point-to-point, switched Ethernet, publish/subscribe or client/server? |
| Safety | Safety goals, freedom from interference, fault containment and fallback? |
| Security | Authentication, authorisation, encryption, integrity, key lifecycle and secure diagnostics? |
| Lifecycle | Versioning, compatibility, diagnostics, calibration and OTA update behaviour? |
| Regional constraints | Radio spectrum, V2X profile, regulatory market and data residency? |

## 6. Security and trust considerations

- Segment networks and use gateway policy to restrict paths between domains.
- Authenticate peers and services using platform-approved mechanisms.
- Protect message integrity and freshness where required by the threat model.
- Do not expose unrestricted diagnostic or calibration access to general-purpose AI agents.
- Treat incoming cloud, V2X and agent-generated data as untrusted until validated.
- Define rate limits, resource quotas and denial-of-service behaviour.
- Log model/service requests with privacy-aware data minimisation.
- Version and test protocol contracts as part of each software and model release.

## 7. Protocol catalogue record

When adding a protocol profile, record its identifier, name, category, specification publisher/document/edition/URL, role, endpoints, transport or binding, data semantics, latency/update-rate/jitter constraints, authentication/integrity/confidentiality mechanisms, safety notes, deployment status and validation evidence.

## References

- [dSPACE — Bus and networking protocols](https://www.dspace.com/en/inc/home/applicationfields/ind-appl/automotive-industry/communication-system.cfm)
- [ITU-T X.1381 — Security guidelines for Ethernet-based in-vehicle networks](https://www.itu.int/rec/T-REC-X.1381)
- [ONNX — Get started](https://onnx.ai/get-started)
- [ROS 2 — Middleware implementations](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Different-Middleware-Vendors.html)
- [AUTOSAR](https://www.autosar.org/)
- [ASAM](https://www.asam.net/)

Always confirm exact specification editions and applicable profiles before implementation. This guide is architectural orientation, not a substitute for licensed standards.

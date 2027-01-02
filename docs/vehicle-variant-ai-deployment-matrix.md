# AIDV Vehicle Variant and AI Deployment Matrix

AIDV consumes vehicle and hardware context from OpenSDV, then describes AI workload placement, model/runtime compatibility and governed actuation. It does not redefine the underlying vehicle platform catalogue.

## Vehicle profiles (illustrative research profiles)

| Vehicle profile | Variant dimension | AI compute placement | Example AI applications |
|---|---|---|---|
| Compact ICE | base / premium / market | MCU signals + optional ADAS domain ECU | driver monitoring, diagnostics anomaly detection |
| Premium ICE | ADAS package / cockpit package | ADAS SoC + cockpit/central compute | perception, occupant intelligence, predictive maintenance |
| Compact BEV | battery size / thermal package | VCU/BMS edge + optional central compute | range estimation, battery health, thermal optimisation |
| Premium BEV | autonomy / cockpit / connectivity tiers | zonal + central HPC + ADAS compute | multimodal assistant, perception, energy orchestration |
| Commercial vehicle | duty cycle / fleet / safety package | gateway + domain controllers | driver/fleet analytics, predictive maintenance, load/route optimisation |
| Research SDV | sensor and compute kit variants | configurable edge/central AI nodes | VLM experiments, sensor fusion, data-centric development |

Profiles are illustrative and must not be represented as OEM production implementations.

## AIDV variant deployment record

Every AI deployment binds:
- vehicle and variant ID, model year, market and feature package;
- OpenSDV architecture profile and compute-node ID;
- exact semiconductor device, board, silicon revision and accelerator;
- OS, hypervisor/partition, BSP, drivers and AI runtime versions;
- model ID, version, format, quantisation, calibration and hardware target;
- input signals/sensors, freshness, units, coordinate frames and data contract;
- output type, confidence/uncertainty, rate, latency and resource budgets;
- fallback behaviour, degraded modes, monitoring and rollback;
- safety boundary, action authority and independent vehicle-side validation;
- evidence, test report, approval state and deployment provenance.

## AI workload classes

| Class | Workload | Typical compute | Critical design constraint |
|---|---|---|---|
| Tiny inference | classification, anomaly score, sensor feature | MCU/DSP/NPU where supported | deterministic memory/time, fixed-point validation |
| Edge perception | camera/radar/lidar perception | ADAS SoC GPU/NPU/DSP | latency, thermal/power, sensor synchronisation |
| Fusion and prediction | multi-sensor fusion, trajectory prediction | domain/central compute | timing, calibration, degraded operation |
| Cabin intelligence | occupant/driver monitoring, voice | cockpit/ADAS SoC | privacy, bounded interaction, availability |
| Generative assistant | language/vision-language assistant | central HPC or cockpit compute | sandboxing, data governance, no direct actuator authority |
| Fleet/cloud model | training, fleet learning, analytics | off-board compute | signed deployment, data quality, OTA governance |

## Model-to-hardware compatibility

A model is not "supported" merely because its framework can export an ONNX/TFLite file. Validate operator coverage, quantisation, compiler, runtime, accelerator driver, memory, throughput, latency, thermal behaviour and safety/security constraints on the exact target.

AI-generated intent must pass through a typed capability API and trusted action gateway. The deterministic vehicle controller retains authority for safety-related actuation.

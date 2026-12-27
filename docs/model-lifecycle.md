# AI Model Engineering Lifecycle

A model intended for an automotive vehicle must be developed and released with evidence about its purpose, data, behaviour, runtime, compute budget, integration boundary and update path. A model file alone is not a deployable automotive feature.

## 1. Lifecycle

```mermaid
flowchart LR
  A["Use case and ODD"] --> B["Dataset governance"]
  B --> C["Training / fine-tuning"]
  C --> D["Offline evaluation"]
  D --> E["Export and conversion"]
  E --> F["Target runtime validation"]
  F --> G["Vehicle integration"]
  G --> H["System / HIL / vehicle validation"]
  H --> I["Signed release package"]
  I --> J["Controlled deployment"]
  J --> K["Monitoring and feedback"]
  K --> B
  H --> L["Rollback / release rejection"]
```

## 2. Lifecycle gates

| Gate | Required activities | Minimum output/evidence |
|---|---|---|
| G0 — Intent | Define user need, intended function, operational design domain (ODD), prohibited use and measurable acceptance criteria | Use-case record, ODD, acceptance criteria, hazard assumptions |
| G1 — Data readiness | Define data sources, collection, consent/rights, labels, quality, coverage, privacy and retention | Dataset manifest, lineage, label policy, split strategy |
| G2 — Model development | Establish reproducible training, experiment configuration, seeds and dependency versions | Training config, source revision, experiment and model identifiers |
| G3 — Model evaluation | Assess accuracy and task-specific metrics, class imbalance, corner cases, robustness, uncertainty and out-of-distribution conditions | Evaluation report, test-set identity, failure analysis |
| G4 — Export/runtime | Convert to intended representation; validate operators, shapes, precision, runtime and target hardware | Export report, runtime profile, compatibility evidence |
| G5 — Vehicle integration | Bind typed inputs/outputs, data freshness, execution scheduling, health monitoring and trust boundary | Interface contract, deployment config, integration tests |
| G6 — System assurance | Verify performance in simulation, SIL/HIL, fault injection and vehicle contexts as applicable | System test results, safety/security evidence, residual issues |
| G7 — Release | Sign and version package; define compatibility, staged rollout and rollback | Release manifest, signature, approvals, rollback package |
| G8 — Operations | Monitor health/performance within policy; review incidents and drift; manage retraining | Monitoring plan, field issue process, change record |

A gate should fail closed when its required evidence is missing. Schedule pressure must not silently convert incomplete validation into a passed gate.

## 3. Model card template

Create a model card for each released model. Record at least:

- Identity: model ID, name, semantic version, digest, status and owner.
- Intended use: purpose, intended function, prohibited uses, operational design domain and vehicle domains.
- Interfaces: input/output contract IDs, schema versions, data units, timing and validity assumptions.
- Training: framework, source revision, dataset manifests and configuration digest.
- Evaluation: metrics, test dataset IDs, known limitations, out-of-distribution strategy and confidence interpretation.
- Deployment: representation, runtime/version, execution provider, target hardware, precision, memory/latency/power budgets.
- Safety/security: action authority, supervisor requirement, fallback and threat assessment.
- Release: package ID, signature reference, approval reference and rollback version.

Model cards should be versioned and reviewed with the model. Adapt the template to the model class, application, legal regime and programme assurance process.

## 4. Data governance

For each dataset or data stream, track:

- Source, collection context, owner and lawful/authorised basis.
- Consent and permitted purpose, including reuse restrictions.
- Vehicle/platform, software baseline, sensor configuration and calibration.
- Timestamp, clock source, synchronisation and missing-data patterns.
- Label schema, annotator/tool version, inter-annotator quality and review.
- Geographic, environmental or operational coverage relevant to the task.
- Dataset split policy to prevent leakage across vehicles, journeys, people or time.
- Personal data, sensitive content, minimisation, retention and deletion requirements.
- Dataset revision, content hash, access history and lineage.

Never upload restricted customer or OEM fleet data into a public repository.

## 5. Target deployment validation

Model interchange does not guarantee executable compatibility. Confirm:

- Target runtime supports the model format and version.
- Required operators and operator versions are implemented by the runtime.
- Tensor shape, dynamic dimension, layout and data type are supported.
- Quantisation and calibration preserve task performance.
- Driver and accelerator versions match the platform release.
- Worst-case latency, jitter, startup, warm-up and resource limits are met.
- Numerical differences and fallback execution paths are characterised.
- Thermal and power behaviour are measured on intended hardware.
- Runtime failure, invalid input and cancellation are tested.

Run checks on target hardware and the intended production-like software baseline.

## 6. Release manifest

A release should identify more than the weight file:

- Model ID, version and cryptographic digest.
- Dataset manifest IDs and training source revision.
- Evaluation report and approval state.
- Model representation, opset/version and runtime compatibility profile.
- Target platform, driver, OS and accelerator constraints.
- Interface contract versions.
- Package signature and trust chain.
- Installation preconditions and compatibility rules.
- Rollback target and recovery behaviour.
- Monitoring/health indicators and data collection policy.

## 7. Continuous improvement

Field feedback should enter a governed engineering loop. Do not automatically train on raw vehicle data or deploy a changed model merely because telemetry is available.

Use a controlled path:

Issue → Data review → Reproduction → Dataset curation → Candidate training → Evaluation → System validation → Approval → Release.

Model drift, distribution shift and newly discovered corner cases should trigger review. They do not, by themselves, authorise an OTA update.

## 8. Verification evidence

Track metrics at multiple levels:

- Model task metrics and uncertainty calibration.
- Robustness under weather, lighting, occlusion, sensor degradation and distribution shifts relevant to the use case.
- End-to-end latency and worst-case execution time where applicable.
- CPU/GPU/NPU/memory/power/thermal utilisation.
- Interface validity, stale-data and sensor-disagreement handling.
- Fault injection and recovery.
- Safety supervisor rejection, arbitration and fallback behaviour.
- Variant/platform and software compatibility.
- Regression across model and dataset revisions.

## Further reading

- [ONNX model format and runtime compatibility](https://onnx.ai/get-started)
- [Qualcomm — AI model portability across vehicle tiers and model years](https://www.qualcomm.com/news/onq/2026/03/snapdragon-digital-chassis-ai-defined-vehicles)
- [NXP — Vehicle-wide intelligence and trusted action](https://www.nxp.com/company/about-nxp/smarter-world-blog/BL-AI-DEFINED-VEHICLE-TRUSTED-ACTION)

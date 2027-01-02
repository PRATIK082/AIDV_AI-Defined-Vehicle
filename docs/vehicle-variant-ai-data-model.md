# Vehicle Variant and AI Deployment Data Model

## Relationship graph

`Vehicle programme → vehicle line → model year → variant → OpenSDV architecture profile → compute node → semiconductor/board → OS/runtime → model deployment → AI capability → action policy → verification evidence`.

## Cascading dropdowns

Vehicle → Model year → Market/trim/powertrain variant → architecture profile → ECU/zone/central compute node → semiconductor and board → OS/hypervisor/BSP → AI accelerator/runtime → model → application/use case → action authority.

Each filter must be based on explicit relationship IDs and compatibility status, not free-text matching.

## Model compatibility tuple

`(SoC SKU, silicon revision, board, BSP, OS, hypervisor, accelerator driver, compiler, runtime, model format, operator set, quantisation, memory budget, power/thermal envelope)`.

Changing any tuple member invalidates prior verification until evidence demonstrates otherwise.

## Model lifecycle and traceability

Dataset and provenance → training/validation → model card → export/quantisation → target compilation → SIL/HIL/bench evaluation → vehicle integration → shadow/canary deployment → monitored release → rollback/deprecation.

Trace each model output to input contracts, source signals, target compute, software baseline, decision policy, verification results and deployment artifact digest.

# Edge and Vehicle AI Runtime

Runtime architecture must support heterogeneous CPU, GPU, NPU, DSP and safety-island compute where available.

Record for each deployment:
- Vehicle ECU/compute target, SoC, memory and accelerator.
- OS, hypervisor/container model, drivers and BSP versions.
- Model representation, operators, precision and tensor contracts.
- Inference runtime and execution provider.
- Startup/warm-up, latency, jitter, throughput, memory, power and thermal measurements.
- Concurrency, scheduling, isolation and watchdog behaviour.
- Runtime health, cancellation, restart and fallback.
- Model/package signature, digest and rollback compatibility.

Model portability is a hypothesis until verified on the intended target hardware and software baseline.

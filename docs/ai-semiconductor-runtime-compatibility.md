# AI Semiconductor, Runtime and Model Compatibility

## Hardware discovery list

The machine-readable dropdown catalogue is [data/ai-semiconductor-catalog.json](../data/ai-semiconductor-catalog.json).

| Vendor | Candidate family | AI hardware / role | Software path to verify |
|---|---|---|---|
| NXP | S32N7 | eIQ Neutron NPU / CAR-V; central intelligence | eIQ Auto, exact device SDK/BSP and model toolchain |
| NXP | S32G / S32Z-E | gateway analytics or real-time signal processing, derivative dependent | eIQ Auto only for supported devices; vendor runtime |
| Renesas | R-Car V4H | deep-learning and computer-vision IP for ADAS | Renesas compiler/runtime, board BSP and model coverage |
| NVIDIA | DRIVE AGX Orin / Thor | GPU/DLA-class high-performance AI compute | DRIVE OS, CUDA, TensorRT and supported model pipeline |
| Qualcomm | Snapdragon Ride | heterogeneous ADAS compute and AI acceleration | Ride SDK, exact SKU BSP and AI SDK |
| Texas Instruments | TDA4VM / Jacinto | C7x DSP, MMA and vision acceleration | Processor SDK, TIDL and target board |
| Infineon | AURIX | MCU-class local analytics / safety-support functions | exact derivative SDK and supported inference libraries |
| STMicroelectronics | Stellar | embedded vehicle-control compute | exact derivative and supported runtime |

## Runtime families

Potential runtime choices, subject to target-specific enablement:
- ONNX Runtime with the correct execution provider.
- TensorRT on supported NVIDIA DRIVE targets.
- NXP eIQ Auto / Neutron path on explicitly supported NXP devices.
- Renesas device-specific AI/vision SDK.
- Qualcomm Snapdragon Ride AI SDK.
- TI TIDL toolchain/runtime.
- TensorFlow Lite/LiteRT where a target backend exists.
- OpenVINO on supported Intel targets (not a generic automotive SoC runtime).
- ROS 2 for integration and research; not itself an automotive safety runtime.

## Required model deployment gates

1. Export/model format and operator support.
2. Quantisation accuracy and calibration.
3. Compiler and accelerator kernel availability.
4. Memory, bandwidth, CPU/GPU/NPU utilisation.
5. End-to-end and worst-case latency under thermal/power constraints.
6. Startup, watchdog, fault detection and recovery.
7. Input validity, sensor time synchronisation and data contract.
8. Cybersecurity, model provenance, signed package and rollback.
9. Functional safety allocation and freedom-from-interference analysis where relevant.
10. Vehicle-side output validation, action policy and fallback.

## Non-negotiable trust boundary

No model, LLM, VLM or agent may directly write to actuator registers, CAN frames or safety-related control outputs. AI requests must use typed, authenticated capability APIs and pass through an independently governed action gateway and deterministic controller. For safety-related functions, complete system evidence and applicable standards remain necessary.

## Official starting references

- [NXP Automotive Edge AI](https://www.nxp.com/applications/technologies/ai-and-machine-learning/automotive-edge-ai:AUTOMOTIVE-EDGE-AI)
- [NXP S32N processors](https://www.nxp.com/products/processors-and-microcontrollers/s32-automotive-platform/s32n-vehicle-super-integration-processors:S32N)
- [Renesas R-Car V4H](https://www.renesas.com/en/products/r-car-v4h)
- [NVIDIA DRIVE AGX](https://developer.nvidia.com/drive/agx)
- [Qualcomm Snapdragon Ride SDK](https://www.qualcomm.com/developer/software/snapdragon-ride-sdk)
- [TI TDA4VM](https://www.ti.com/product/TDA4VM)

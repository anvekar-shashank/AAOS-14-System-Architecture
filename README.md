# Android Automotive OS (AAOS) 14: System Architecture & Emulation

![Platform](https://img.shields.io/badge/Platform-AOSP%2014-green?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-Linux%20%7C%20Ubuntu%2024.04-orange?style=for-the-badge)
![Emulation](https://img.shields.io/badge/Emulation-Cuttlefish%20%7C%20Android%20Studio-blue?style=for-the-badge)

## 📋 Project Overview
[cite_start]This project involves the architecture-aligned implementation, compilation, and validation of the Android Automotive OS (AAOS) 14 based on the official Android Open Source Project (AOSP) framework[cite: 162, 190]. [cite_start]The system was successfully built from source, initialized, and validated within a virtualized execution environment running on an Ubuntu 24.04 LTS host[cite: 203, 230].

## ⚙️ AOSP Architecture Validation Pipeline
The implementation successfully progressed through all six critical layers of the Android system architecture:

### 1. Linux Kernel & GKI
* [cite_start]Utilized the AOSP Android Common Kernel (ACK) without custom modifications to ensure strict compliance[cite: 191, 192].
* [cite_start]Successfully built and deployed the Generic Kernel Image (GKI) and dynamically loadable modules for the emulator[cite: 210, 218].

### 2. Native Daemons & Libraries
* [cite_start]Verified the successful boot-time initialization of critical native daemons including `init`, `logd`, `healthd`, and `storaged`[cite: 301, 303, 304, 305, 306].
* [cite_start]Validated core native libraries (`libc`, `liblog`, `libutils`) and confirmed `libbinder` functionality for Inter-Process Communication (IPC)[cite: 311, 312, 313, 314].

### 3. Hardware Abstraction Layer (HAL)
* [cite_start]Abstracted hardware interfaces using Cuttlefish for the emulated environment[cite: 343].
* [cite_start]Integrated software-based graphics rendering (SwiftShader) to bypass the requirement for a dedicated physical GPU[cite: 350].

### 4. ART & System Services
* [cite_start]Confirmed stable initialization of the Android Runtime (ART) for managed bytecode execution[cite: 382, 389].
* [cite_start]Successfully launched the `system_server` process, enabling critical services like `ActivityManagerService`, `PackageManagerService`, and `SurfaceFlinger`[cite: 429, 430, 433, 438].

### 5. Android Framework & UI
* [cite_start]Booted the system to a stable post-boot state, successfully loading the Android framework APIs and the Automotive System UI[cite: 486, 559, 560, 561].

## 🚀 Execution & Validation Methods
The built AAOS 14 image was validated using two primary emulation targets:
1. **Android Studio Virtual Device:** Successfully launched the "Automotive Ultrawide" profile, confirming functional Kernel-to-HAL and ART-to-Framework execution pipelines.
2. [cite_start]**Cuttlefish (Localhost):** Initialized host-side services and launched the Cloud Android web interface to validate HTTP server initialization and host networking[cite: 649, 660, 662, 663].

## 📈 Current Status & Known Emulator Constraints
[cite_start]The system architecture is fully functional up to the Framework layer[cite: 574]. [cite_start]As this is an emulated deployment without physical automotive hardware or GPU passthrough, graphics rendering relies on software (SwiftShader), resulting in expected high CPU utilization and WebRTC streaming limitations during Cloud Android testing[cite: 370, 666, 667, 569].

---
*👉 See the `/assets` folder for screencast demonstrations of the AAOS 14 boot sequence and UI interaction.*

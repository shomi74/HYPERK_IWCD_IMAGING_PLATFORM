# Hyper-K / IWCD Imaging Platform

Embedded detector imaging and camera-control electronics platform developed for Hyper-Kamiokande and IWCD instrumentation systems.

This repository acts as a system-level project hub connecting multiple embedded hardware developments involving CM5 integration, Teensy-based control systems, PoE operation, detector imaging, camera interfaces, motor control, power-path management, environmental sensing, and remote instrumentation deployment.

---

# Project Family

| Project | Status | Description |
|---|---|---|
| IWCD_CM5_CAMERA_CARRIER | Embedded carrier board | CM5-based carrier board for Sony A7R IV detector imaging, PoE operation, USB communication, and mixed-voltage power distribution. |
| IWCD_CAM_CTRL | Embedded control board | Teensy-based camera-control and power-management board with dummy battery control, motor-driver interface, environmental sensing (temperature, humidity, pressure), and operational state management. |
| HYPERK_CM5_ZWO_CAMERA_CARRIER | Embedded carrier board | CM5-based carrier board for ZWO ASI6200 detector imaging and 12 V camera power distribution. |
| HYPERK_LENS_SENSOR_CTRL | Embedded control board | Teensy-based lens-control and environmental sensor interface board for Hyper-K detector instrumentation. |

---

# System Overview

The platform consists of two related detector imaging systems sharing a common embedded-system philosophy while using deployment-specific hardware architectures.

## IWCD Imaging System

The IWCD system uses:

- Sony A7R IV 61 MP detector imaging
- CM5-based embedded carrier architecture
- PoE-powered operation
- USB 3.0 and USB 2.0 communication
- 8 V camera power rail
- 12 V motor-driver rail
- Teensy-based embedded power and control system
- Environmental sensor integration
- Remote detector imaging infrastructure

The system implements state-dependent power-path management for charging and operating modes.

### Charging State

- Camera OFF
- External battery charging enabled
- USB-C charging active
- CM5 operational
- Camera isolated from operating power path

### Operating State

- Camera ON
- 8 V camera rail enabled
- 12 V motor-driver system active
- Charging disabled
- Embedded controller supervises operational sequencing

---

## Hyper-K Imaging System

The Hyper-K system uses:

- ZWO ASI6200 detector imaging
- CM5-based embedded carrier architecture
- USB imaging interface
- 12 V camera power distribution
- Teensy-based lens and environmental sensor controller
- Detector instrumentation integration

---

# Engineering Themes

- Embedded hardware systems
- SBC integration
- CM5 carrier-board development
- PoE power architecture
- Mixed-voltage power-tree design
- Power-path management
- Embedded supervisory control
- Camera-control electronics
- USB imaging interfaces
- Environmental sensing
- Motor-control integration
- Detector instrumentation
- Remote deployment hardware
- System integration and validation

---

# Hardware Development Workflow

Each subproject follows an industrial-style hardware development workflow:

1. Requirements definition
2. System architecture
3. Interface definition
4. Power-tree development
5. Embedded controller integration
6. PCB layout and grounding strategy
7. Bring-up and debugging
8. Validation and deployment testing
9. Detector-system integration
10. Deployment support and maintenance

---

# Related Repositories

- [IWCD_CM5_CAMERA_CARRIER](https://github.com/shomi74/IWCD_CM5_CAMERA_CARRIER)
- [IWCD_CAM_CTRL](https://github.com/shomi74/IWCD_CAM_CTRL)
- [HYPERK_CM5_ZWO_CAMERA_CARRIER](https://github.com/shomi74/HYPERK_CM5_ZWO_CAMERA_CARRIER)
- [HYPERK_LENS_SENSOR_CTRL](https://github.com/shomi74/HYPERK_LENS_SENSOR_CTRL)

---

# Portfolio Positioning

This project family demonstrates:

- embedded hardware development
- CM5 and SBC integration
- PoE-powered imaging systems
- embedded supervisory control systems
- mixed-voltage power architecture
- camera-control electronics
- embedded Linux hardware integration
- detector instrumentation deployment
- system-level debugging and validation
- remote imaging infrastructure engineering

---

# Author

Shomi Ahmed  
Electrical Engineer / Scientific Instrumentation Developer

Specializing in:

- mixed-signal PCB systems
- detector instrumentation
- embedded hardware platforms
- SBC integration
- power-system architecture
- scientific imaging infrastructure

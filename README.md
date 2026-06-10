# IWCD_CAM_COMPUTE

## IWCD PoE-Powered CM5 Camera Compute Board

Public documentation repository for the **IWCD_CAM_COMPUTE** board: a PoE-powered CM5 compute and USB3 camera interface board for the IWCD / Hyper-K photogrammetry imaging system.

This board provides the compute-side hardware for the camera node and works together with the separate **IWCD_CAM_CTRL** board, which handles real-time hardware control, motor control, camera power switching, proximity sensing, and environmental sensors.

---

## Project Summary

The IWCD_CAM_COMPUTE board is intended to provide:

- PoE+ / PoE++ powered embedded compute
- CM5-based local camera control and networking
- USB3 camera interface
- USB2 service / OTG interface
- Ethernet communication
- power conversion from PoE bus to internal rails
- interface path to the IWCD_CAM_CTRL board

The goal is to replace long USB/HDMI extender-based camera infrastructure with a local embedded compute architecture suitable for constrained detector-camera housings.

---

## Target Power Architecture

The IWCD target is **PoE+ minimum**, with PoE++ compatibility considered if the final power budget requires it.

Do not describe the IWCD PoE input as generic 48V.  
For PoE+ / PoE++ systems, the input bus should be treated as a nominal **50–57V PoE bus** after negotiation/injection.

```text
PoE+ / PoE++ Input
        ↓
RJ45 + Magnetics
        ↓
PoE Rectification / Protection
        ↓
50–57V PoE Bus
        ↓
Isolated PoE DC/DC Conversion
        ↓
12V System Rail
        ↓
5V CM5 Rail
        ↓
CM5 + USB3 Camera Interface
```

---

## System-Level Role

| Board | Role |
|---|---|
| IWCD_CAM_COMPUTE | PoE-powered CM5 compute, Ethernet, USB3 camera interface, service USB |
| IWCD_CAM_CTRL | Teensy-based control, camera power switching, stepper motor, proximity sensor, environmental sensors |

---

## Main Design Goals

- Use PoE+ as the baseline IWCD power input
- Support future PoE++ compatibility if power budget requires
- Provide local embedded compute for camera operation
- Support USB3 camera data path
- Support Ethernet-based remote operation
- Separate compute/high-speed interfaces from low-level control electronics
- Improve reliability compared with long USB/HDMI extender chains
- Support structured bring-up, validation, and deployment documentation

---

## Recommended Net Naming

Suggested schematic/power net naming:

```text
V_POE_IN
V_POE_RECT
V_POE_BUS
V12_FROM_POE
V12_MAIN
V5_CM5
V8_CAMERA
```

Avoid using generic `VIN_48V` naming for the IWCD PoE-only design unless a separate external DC input variant is intentionally added.

---

## Repository Scope

This public repository contains:

- requirements
- architecture documentation
- power-tree notes
- bring-up plan
- validation plan
- deployment notes
- selected images and design-review notes

Implementation-level files are maintained separately in the private engineering repository:

```text
IWCD_CAM_COMPUTE_ENGINEERING
```

The private repository contains:

- KiCad source files
- manufacturing outputs
- BOM and procurement files
- firmware and scripts
- internal engineering notes
- fabrication and assembly package

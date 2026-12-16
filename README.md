# Autonomous Agricultural Variable-Rate Spraying UAV (`ZİHA`) Design

![Domain](https://img.shields.io/badge/Domain-Aerial_Robotics_%26_Precision_Agriculture-10B981?style=flat-square)
![Airframe](https://img.shields.io/badge/Airframe-Heavy--Lift_Coaxial_Multi--Rotor-0284C7?style=flat-square)
![Framework](https://img.shields.io/badge/R%26D_Framework-T%C3%9CB%C4%B0TAK_1002--A_Design_Study-F59E0B?style=flat-square)

> **Author:** Bahy Burham — *Mechatronics Engineering, Sakarya University of Applied Sciences (SUBÜ)*

---

## Overview

Conventional uniform crop spraying wastes agrochemicals, contaminates soil and groundwater, and exposes operators to hazardous aerosols. Integrating **autonomous multi-rotor flight** with **dynamic variable-rate dosing (`Değişken Oranlı Püskürtme`)** enables precision site-specific application tailored to real-time crop health and ground speed.

Developed within the **TÜBİTAK 1002-A Rapid Support R&D framework**, this project presents the **3D mechanical airframe CAD design and mechatronic spraying system architecture** of a heavy-lift **coaxial multi-rotor agricultural UAV (`ZİHA`)**.

<p align="center">
  <img src="./assets/uav_coaxial_isometric_cad.png" alt="Coaxial Multi-Rotor Agricultural Spraying UAV Isometric CAD" width="92%" />
</p>

---

## Airframe & Spraying Subsystem CAD Views

| Front Elevation — Wide Multi-Nozzle Spray Boom & Dual Pumps | Right Profile — Central Liquid Payload Tank & Landing Skid |
| :---: | :---: |
| <img src="./assets/uav_front_spray_boom_cad.png" alt="Front View Agricultural UAV Spray Boom" width="460" /> | <img src="./assets/uav_side_profile_cad.png" alt="Side View Agricultural UAV Pump and Tank" width="460" /> |

---

## Mechatronic System Highlights

1. **Coaxial Heavy-Lift Propulsion Matrix:** Rectangular structural truss airframe equipped with **coaxial counter-rotating rotor pairs** distributed symmetrically around the center of gravity (`CoG`), maximizing vertical thrust-to-footprint ratio while compensating sloshing payload shifts as the tank empties.
2. **Centralized Low-Slosh Payload Tank & Dual-Pump Delivery:** Centered rectangular chemical tank mounted directly beneath the structural cross-frame to minimize pitch/roll inertia variation during autonomous waypoint turns, feeding dual pressurized diaphragm pumps.
3. **Full-Span Multi-Nozzle Spray Boom:** Extended lateral spray manifold positioned below the rotor downwash wake so prop-wash airflow drives atomized droplets deep into the crop canopy while minimizing wind drift.
4. **Dynamic Variable-Rate Dosing Architecture:**

```mermaid
flowchart LR
    GPS["GNSS / RTK Waypoint\n& Ground Speed"] --> FC["Autonomous Flight\n& Dosing Controller"]
    SENS["Crop / Canopy Density\n& Flow Feedback"] --> FC
    FC -->|Attitude & Thrust| ESC["Coaxial Brushless\nRotor Matrix"]
    FC -->|PWM Flow Regulation| PUMP["Dual Pressurized\nMetering Pumps"]
    PUMP --> BOOM["Multi-Nozzle Downwash-Assisted\nSpray Boom"]
```

---

## Repository Structure

```text
autonomous-agricultural-spraying-uav/
├── assets/
│   ├── uav_coaxial_isometric_cad.png   # 3D isometric CAD assembly of coaxial multi-rotor airframe
│   ├── uav_front_spray_boom_cad.png    # Front elevation showing full-width multi-nozzle boom & dual pumps
│   └── uav_side_profile_cad.png        # Side elevation showing tank, pump manifold & landing gear geometry
└── README.md
```

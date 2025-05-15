# Project Block Diagram

![Block Diagram drawio](https://github.com/user-attachments/assets/ad46cef7-60df-4c25-bd13-2d8b7a5f74d6)


# Wireless Network Communications 

## BLE Message Protocol 
![image](https://github.com/user-attachments/assets/c6645f70-956b-4042-81e9-c5ccbc637f64)


## Blockchain Data Format
![image](https://github.com/user-attachments/assets/588995bf-87ec-4d20-8c18-3fbb8984748e)


# DIKW Pyramid Abstraction
<img width="899" alt="Screenshot 2025-05-14 at 3 38 52 pm" src="https://github.com/user-attachments/assets/ad0520f5-3dc3-4e0a-8e3e-4a585c5855e3" />

Our project is mainly operating in the Data and Information Levels of this pyramid.


## Gantt
```mermaid
---
config:
  theme: neo
---
gantt
    title Hermes-Azure: Trusted Environmental Supply Chain Monitoring Timeline (Starting May 12, 2025)
    dateFormat  YYYY-MM-DD
    excludes    weekends
    %% `%%` is a comment in mermaid syntax

    section Planning & System Design
    Research & System Architecture Design     :done, crit, 2025-05-12, 3d
    Project Milestone 1 Prep & Report       :crit, 2025-05-13, 2025-05-16

    section Mobile Node Development (Thingy52)
    Thingy52: ZephyrOS & Core Sensor Drivers (Temp,Hum,Accel) : 2025-05-14, 3d
    Thingy52: BLE Data Packaging & Transmission (iBeacon-like) : 2025-05-19, 2d
    Thingy52: Advanced Sensors (Pressure,Color,Gas) & Power Mgmt : 2025-05-21, 3d

    section Base Node Development (NRF52840DK)
    NRF52840DK: BLE Scanner & Data Ingestion Logic : 2025-05-14, 4d
    NRF52840DK: Blockchain Core Implementation & Crypto Signing : 2025-05-20, 4d

    section User Interface Development (M5Core2)
    M5Core2: UI Framework Setup & Basic Data Display  : 2025-05-19, 3d
    M5Core2: Real-time Data Visualization & Alert System : 2025-05-22, 3d

    section System Integration & Blockchain Network
    End-to-End Data Flow (Mobile -> Base -> Initial Blockchain Commit) : 2025-05-23, 3d
    Blockchain Network Synchronization & Stakeholder Data Verification : 2025-05-28, 2d

    section Testing & Finalization
    KPI Verification (Integrity, Latency, Alerts, UI, Power) : 2025-05-27, 3d
    Final System Polish, Bug Fixing & Documentation : 2025-05-29, 1d

    section Milestones
    Project Milestone 1 Presentation      :milestone, 2025-05-16, 0d
    Final Project Submission              :milestone, 2025-05-30, 0d
```

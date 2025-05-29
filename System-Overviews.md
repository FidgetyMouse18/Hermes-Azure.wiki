# Project Block Diagram

![Block Diagram drawio](https://github.com/user-attachments/assets/ad46cef7-60df-4c25-bd13-2d8b7a5f74d6)

# Software Flowcharts
![image](https://github.com/user-attachments/assets/3c3a382d-5996-413f-b927-95f8a4cec3be)


# Wireless Network Communications 

## BLE Message Protocol 
![BLE Message](https://github.com/user-attachments/assets/65485138-d568-41d5-8dfd-a2c3fc4aa96b)


## Blockchain Data Format
![Blockchain](https://github.com/user-attachments/assets/50f20dd6-9204-49a8-b67c-6d14e34004df)

## Blockchain Diagram
![Blockchain drawio](https://github.com/user-attachments/assets/c17a594c-ca98-4496-af49-0fefd34a1b7a)

## Message Protocol Diagram

```mermaid
sequenceDiagram
    participant MN as Mobile Node
    participant BS as Base Station
    participant BC as Blockchain
    participant M5 as M5Core2
    participant GUI as Electron GUI

    MN->>BS: Send sensor data via BLE
    BS->>BS: Timestamp and sign data
    BS->>BC: Upload to blockchain via WiFi
    BC->>M5: Pull data from blockchain
    M5->>M5: Check if data exceeds thresholds
    alt Threshold exceeded
        M5->>M5: Trigger alert (vibration/display)
    end
    BC->>GUI: Pull data from blockchain
    GUI->>GUI: Display data
```

# DIKW Pyramid Abstraction
<img width="899" alt="Screenshot 2025-05-14 at 3 38 52 pm" src="https://github.com/user-attachments/assets/ad0520f5-3dc3-4e0a-8e3e-4a585c5855e3" />

Our project is mainly operating in the Data and Information Levels of this pyramid.


# Gantt
```mermaid
gantt
    title Hermes-Azure, Trusted Environmental Supply Chain Monitoring Timeline (Starting May 12, 2025)
    dateFormat  YYYY-MM-DD
    excludes    weekends

    section Planning & System Design
    Research & System Architecture Design      :done,  2025-05-12, 3d
    Project Milestone 1 Prep & Report          :crit,  2025-05-13, 3d

    section Mobile Node Development (Thingy52)
    Thingy52 ZephyrOS & Core Sensor Drivers    :       2025-05-14, 3d
    BLE Packaging & Transmission               :       2025-05-19, 2d
    Advanced Sensors & Power Management        :       2025-05-21, 3d

    section Base Node Development (nRF52840-DK)
    BLE Scanner & Data Ingestion               :       2025-05-14, 4d
    Blockchain Core & Crypto Signing           :       2025-05-20, 4d

    section UI Development (M5Core2)
    UI Framework & Basic Data Display          :       2025-05-19, 3d
    Real-time Visualization & Alerts           :       2025-05-22, 3d

    section Integration & Blockchain Network
    End-to-End Data Flow                       :       2025-05-23, 3d
    Network Sync & Data Verification           :       2025-05-28, 2d

    section Testing & Finalization
    KPI Verification (Integrity, Latency, UI)  :       2025-05-27, 3d
    Final Polish, Bug Fixes & Documentation    :       2025-05-29, 1d

    section Milestones
    Milestone 1 Presentation                   :milestone, 2025-05-16, 0d
    Final Project Submission                   :milestone, 2025-05-30, 0d
```

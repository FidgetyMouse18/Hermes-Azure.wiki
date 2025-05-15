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
title Hermes-Azure Project Timeline (Starting May 12, 2025)
    dateFormat  YYYY-MM-DD
    excludes    weekends
    %% `%%` is a comment in mermaid syntax

    section Planning
    Research and Initial Design             :done, 2025-05-12, 3d
    Project Milestone 1 Prep              :crit, 2025-05-13, 2025-05-16

    section Mobile Node (Thingy52)
    ZephyrOS & Core Sensor Integration (Temp,Hum,Accel) : 2025-05-14, 3d
    BLE Data Packaging & Transmission       : 2025-05-19, 2d
    Advanced Sensors & Power Management     : 2025-05-21, 3d

    section Base Node (NRF52840DK)
    BLE Scanner & Data Parser Dev          : 2025-05-14, 4d
    Blockchain Core & Crypto Signing       : 2025-05-20, 4d %% Extended to allow mobile node to catch up

    section User Interface (M5Core2)
    M5Core2 Display & Basic UI              : 2025-05-19, 3d
    Real-time Data Viz & Alert System       : 2025-05-22, 3d

    section System Integration & Blockchain Network
    Mobile-to-Base Data Flow & Initial Blockchain Commit : 2025-05-22, 4d %% Starts when Base Node Crypto is nearly done and M5Core2 UI is progressing
    Blockchain Network & Stakeholder Data Access  : 2025-05-27, 2d

    section Testing & KPIs
    KPI Verification (Integrity, Latency, Alerts, UI) : 2025-05-27, 3d %% Overlaps with final integration
    System Stability & Final Polish       : 2025-05-29, 1d %% Shortened to fit

    section Milestones
    Project Milestone 1 Presentation      :milestone, 2025-05-16, 0d
    Final Project Submission              :milestone, 2025-05-30, 0d
```

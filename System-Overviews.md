# System Overview 

## Hardware Architecture - Block Diagram of System

## Software Block Diagram of Nodes etc


# Wireless Network Communications 

## Message Protocol Diagram 


# DIKW Pyramid Abstraction
<img width="899" alt="Screenshot 2025-05-14 at 3 38 52 pm" src="https://github.com/user-attachments/assets/ad0520f5-3dc3-4e0a-8e3e-4a585c5855e3" />

Our project is mainly operating in the Data and Information Levels of this pyramid.

graph TD
  subgraph Sensor Node (Thingy-52)
    S1[Temp/Humidity]
    S2[Accelerometer]
    MCU1(nRF52832)<br>Zephyr&nbsp;OS
    S1 & S2 --> MCU1 --> BLE
  end
  subgraph Base Node (nRF52840-DK)
    MCU2(nRF52840)<br>Zephyr&nbsp;OS
    WiFi((Wi-Fi/Eth))
    Ledger[Private Blockchain&nbsp;Core]
    BLE --> MCU2
    MCU2 --> WiFi --> Ledger
  end
  subgraph UI Node (M5Core2)
    LCD[Touch LCD + Haptics]
    LCD --> WiFi
  end
  Ledger -->|REST/WebSocket| Dashboard((Azure&nbsp;Web&nbsp;Dashboard))
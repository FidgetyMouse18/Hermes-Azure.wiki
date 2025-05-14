# Project Title
Hermes - Azure : Trusted Environmental Supply Chain Monitoring

**Topic C: Trusted Environmental Supply Chain Monitoring**


# Descripton and Scenario
Sensitive products such as pharmaceuticals, perishable foods, electronic components require strict enviromental controls during transport. Traditional monitoring methods either do not exist or are subject to a lack of transparency, or gaps in recording. Hermes-Azure is an innovative approach to supply chain monitoring that uses blockchain technology in order to create end-to-end, verifiable visibility that all stakeholders can trust. ​

Each shipping container/ section of the supply chain is equipped with a lightweight mobile sensor node that gathers all of the required enviromental data and transmits it to the base node via BLE. This may include C02, Humidity, etc(Expand this?). These readings are then timestamped, cryptographically signed, and commited to a blockchain distributed across all nodes in the network. ​

Stakeholders can visualize enviromental parameters on the m5core2, a lightweight LCD screen that displays thresholds for the desired … .If a predefined threshold is exceeded, the system immediately triggers a warning through this interface. End users can also verify the complete handling history of products as well as historical data on a dashboard.

# Sensor Integration

## System Architecture

### Hardware Components:

Mobile Nodes:

 - Thingy52 Nordic Boards running ZephyrOS
 - Environmental sensors: temperature, humidity, accelerometer (shock detection)
 - Battery power with power management
 - BLE wireless communication


Base Node:

 - Nordic NRF52840DK
 - Network connectivity (WiFi/Ethernet)
 - Manages the blockchain 
 - Collects data from Sensor Nodes 


User Interface Node:

 - M5Core2 (serving as an actuator with display and vibration capabilities)
 - Touchscreen interface for configuration and alerts
 - Real-time visualization of environmental data
 - Warnings if enviromental parameters exceed predefined thresholds


# Deliverables and KPIs 
​
Data Integrity: 100% verification of data authenticity through blockchain validation, with no possibility of undetected tampering.​

Network Performance: <Y second latency between sensor reading and blockchain commitment under normal operation.​

Alert Responsiveness: Critical threshold violations trigger alerts within X seconds of detection.​

User Interface Responsiveness: M5Core2 display updates within Z seconds of receiving new sensor data and alerts.

we need one more here

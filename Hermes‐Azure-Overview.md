# Project Title
Hermes - Azure : Trusted Environmental Supply Chain Monitoring

**Topic C: Trusted Environmental Supply Chain Monitoring**


# Descripton and Scenario
Sensitive products such as pharmaceuticals, perishable foods, electronic components require strict enviromental controls during transport. Traditional monitoring methods either do not exist or are subject to a lack of transparency, or gaps in recording. Hermes-Azure is an innovative approach to supply chain monitoring that uses blockchain technology in order to create end-to-end, verifiable visibility that all stakeholders can trust. ​

Each shipping container/ section of the supply chain is equipped with a lightweight mobile sensor node that gathers all of the required enviromental data and transmits it to the base node via BLE. These readings are then timestamped, cryptographically signed, and commited to a blockchain distributed across all nodes in the network. ​

Stakeholders can visualize enviromental parameters on the m5core2, a lightweight LCD screen that will also display the current readings alongside desired thresholds for these readings. If a predefined threshold is exceeded, the system immediately triggers a warning through this interface. End users can also verify the complete handling history of products as well as historical data on a dashboard.

# Sensor Integration

## System Hardware

Mobile Nodes:

 - Thingy52 Nordic Boards running ZephyrOS
 - also Disco board
 - Environmental sensors: temperature, humidity, accelerometer (shock detection)
 - Battery power with power management
 - BLE wireless communication


Base Node:

 - Nordic NRF52840DK
 - Network connectivity (WiFi)
 - Manages the blockchain 
 - Collects data from Sensor Nodes 


User Interface Node:

 - M5Core2 (serving as an actuator with display and vibration capabilities)
 - Touchscreen interface for configuration and alerts
 - Real-time visualization of environmental data
 - Warnings if enviromental parameters exceed predefined thresholds

## Sensor Information

Information from the below sensors will be packaged in a proprietary bluetooth message format, and then transmitted to the base node. 

The base node will filter over UUID and other parameters to find the relevant data, then timestamp and sign the data, sending it to the cryptographically secure blockchain.

### Pressure Sensor 
- LPS22HB Sensor on Thingy52 
- Measures pressure in hPa

### Humidity Sensor 
- HTS221 Sensor on Thingy52 
- Measures Humidity from 0 - 100%

### Colour Sensor 
- BH1745NUC Sensor on Thingy52
- For Light Sensitive products 
- Measures RGB with 0.005 - 40k dynamic range

### Gas Sensor 
- CCS811 Sensor on Thingy52 
- Measures TVOC

Other Sensors may include a magnometer, as well as a combination of accelerometer + microphone on the thingy52 to detect impact collisions.


# Deliverables and KPIs 
​
Data Integrity: 100% verification of data authenticity through blockchain validation, with no possibility of undetected tampering.​

Network Performance: <1.5 second latency between sensor reading and blockchain commitment under normal operation.​

Alert Responsiveness: Critical threshold violations trigger alerts within 2-3 seconds of detection.​

User Interface Responsiveness: M5Core2 display updates within 1 second of receiving new sensor data and alerts.

Dashboard: Electron Dashboard successfully identifies the totality of the supply chain, with node identifiers, historical data, and current data.

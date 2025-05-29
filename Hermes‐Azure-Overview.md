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
 - Environmental sensors: temperature, humidity, pressure, tvoc, rgb light and accelerometer
 - Battery power with power management
 - BLE wireless communication


Base Node:

 - Disco L475 IOT01
 - Network connectivity (WiFi)
 - Data uploader for Blockchain
 - Collects data from Sensor Nodes 


User Interface Node:

 - M5Core2 (serving as an actuator with display and vibration capabilities)
 - Touchscreen interface for configuration and alerts
 - Real-time visualization of environmental data
 - Warnings if environmental parameters exceed predefined thresholds

## Sensor Information

Information from the below sensors will be packaged in a proprietary Bluetooth message format, and then transmitted to the base node. 

The base node will filter over UUID and other parameters to find the relevant data, then timestamp and sign the data, sending it to the cryptographically secure blockchain.

### Pressure Sensor 
- LPS22HB Sensor on Thingy52 
- Measures pressure in hPa

### Humidity Sensor 
- HTS221 Sensor on Thingy52 
- Measures Humidity from 0 - 100%

### Temperature Sensor 
- HTS221 Sensor on Thingy52 
- Measures temperature in °C

### Colour Sensor 
- BH1745NUC Sensor on Thingy52
- For Light Sensitive products 
- Measures RGB with 0.005 - 40k dynamic range

### Gas Sensor 
- CCS811 Sensor on Thingy52 
- Measures TVOC

### Acceleration Sensor 
- LIS2DH12 Sensor on Thingy52 
- Measures Acceleration in x, y and z axis

## Blockchain Integration

**Summary**  
Hermes-Azure leverages Hyperledger Fabric to record and manage sensor data. Hyperledger Fabric is an open-source, enterprise-grade permissioned distributed ledger technology (DLT) platform designed for enterprise contexts, offering a modular and versatile architecture that satisfies diverse industry use cases and advanced privacy controls to ensure data is shared only among authorized participants.

### Network Architecture  
The network comprises four primary components:  
- **Ordering Service** for establishing consensus via Raft, sequencing transactions into blocks
- A private channel named **`sensordata`** that isolates sensor-data transactions among participating peers  
- **Peer nodes** that validate, endorse, and commit transactions to the ledger

### Components

#### Ordering Service  
The ordering service sequences endorsed transactions into blocks and distributes them to peers, ensuring total order and consistency.

#### Channel: `sensordata`  
A channel in Fabric is a private "subnet" of communication for a defined set of organizations, shared ledger, chaincodes, and nodes.

#### Peer Nodes  
Peers host both the ledger and chaincode container, validate transaction proposals, endorse them, and maintain world state. Hermes-Azure deploys the `sensorCC` chaincode on multiple peers across Org1 and Org2 to achieve redundancy and horizontal scaling.

#### Chaincode: `sensorCC`  
Chaincode is Fabric's smart contracting system for processing sensor readings, enforcing validation, and committing data to the ledger. It runs in isolated Docker containers, decoupled from ordering, for security and modularity.

# Deliverables and KPIs 
​
Data Integrity: 100% verification of data authenticity through blockchain validation, with no possibility of undetected tampering.​

Network Performance: <10 second latency between sensor reading and blockchain commitment under normal operation.​

Alert Responsiveness: Critical threshold violations trigger alerts within 2-3 seconds of detection.​

User Interface Responsiveness: M5Core2 display updates within 1 second of receiving new sensor data and alerts.

Dashboard: Electron Dashboard successfully identifies the totality of the supply chain, with node identifiers, historical data, and current data.

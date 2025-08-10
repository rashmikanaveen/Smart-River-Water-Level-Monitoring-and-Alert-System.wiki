## System Workflow

1. The sensor unit measures water level and temperature.  
2. Data is transmitted via LoRa to the gateway unit.  
3. The gateway connects to WiFi and sends formatted data to the backend via MQTT.  
4. The backend processes and stores the data, then pushes updates to the frontend via WebSockets.  
5. The frontend displays real-time water level and alerts the user as needed.

---


## State Diagrams

### Sensor Unit State Diagram

![Sensor Unit](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/State%20Diagrams/Sensor%20Unit%20State%20Diagram.svg)

### Gateway Unit State Diagram

![Gateway Unit](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/State%20Diagrams/Gateway%20Unit%20State%20Diagram.svg)

### Backend Server State Diagram

![Backend Server State Diagram](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/State%20Diagrams/Backend%20Server%20State%20Diagram.svg)

### Frontend State Diagram

![Frontend State Diagram](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/State%20Diagrams/Frontend%20State%20Diagram.svg)

---
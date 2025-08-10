# Software Architecture

This system adopts a **layered architecture** to separate hardware, backend, and frontend components, enabling flexibility and scalability.

## Components

- **Backend (FastAPI)**  
  Acts as the central server receiving sensor data via MQTT from the gateway, processing it, storing it, and pushing real-time updates to the frontend via WebSockets.  
  We chose FastAPI over alternatives (like Node.js) due to its speed, ease of integration with Python-based analytics, and scalability for future features such as prediction models and data analysis.

- **Frontend (Next.js)**  
  Provides a responsive UI displaying real-time water level data and alerts by subscribing to WebSocket updates from the backend.

- **Gateway Unit**  
  Receives sensor data via LoRa, formats it, and forwards it to the backend over WiFi using MQTT protocol.

## Why Use a Backend?

Implementing a backend layer brings several important benefits to our system:

- **Hardware Abstraction:**  
  The backend decouples frontend and user interfaces from the hardware specifics. This means if sensor units or communication modules change (e.g., switching from LoRa to cellular or removing the gateway), the frontend and backend APIs can stay the same without major rewrites.

- **Scalability & Flexibility:**  
  Adding new features such as data analytics, machine learning predictions, or additional alerting logic is easier and centralized in the backend, without changing hardware or frontend code.

- **Centralized Data Processing & Storage:**  
  The backend collects, validates, processes, and stores data reliably, enabling consistent and historical data access.

- **Real-time Communication with WebSockets:**  
  WebSockets enable pushing updates instantly to the frontend, giving a near real-time user experience without constant polling.

- **Efficient Device Communication with MQTT:**  
  MQTT is a lightweight, reliable messaging protocol perfect for IoT communication between the gateway and backend, optimizing bandwidth and power consumption.

- **Security & Access Control:**  
  The backend provides a controlled gateway for authenticating users and securing data transmissions.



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
## LoRa Limitations on Real-time Communication

During development, we found that LoRa’s low bandwidth and latency make it unsuitable for true real-time data streaming. Hence, data transmissions occur at intervals of approximately **30 seconds to 1 minute**, which balances power consumption and monitoring needs. Real-time alerts are generated based on this data update frequency.




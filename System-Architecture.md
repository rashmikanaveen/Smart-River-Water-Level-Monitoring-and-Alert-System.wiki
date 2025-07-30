System Architecture![system-architecture](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/system-higiLevel_architecture.png)


## System Overview

- **Low-cost** and **modular** design using ESP32, LoRa, and Wi-Fi.
- Measures **distance from sensor to water surface** and calculates relative water level.
- Supports **multiple units**, each with a unique `unit_id`.
- Sends data via **LoRa → MQTT → FastAPI backend → Web App**.
- **Backend handles calculations**, comparisons with normal level, and triggers alerts.
- **Frontend allows renaming units**, viewing real-time and historical data, and managing thresholds.

---



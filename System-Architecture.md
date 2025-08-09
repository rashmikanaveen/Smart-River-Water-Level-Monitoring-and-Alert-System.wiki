System Architecture![system-architecture](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/system-higiLevel_architecture.svg)


## Overview

This system is designed to provide a low-cost, scalable solution for monitoring river water levels in real time. It addresses the shortcomings of existing expensive and high-maintenance solutions by using commonly available components such as ultrasonic sensors, temperature sensors, LoRa modules, and ESP32 microcontrollers. The system monitors water height with reference to a fixed normal level and sends data through a multistage pipeline ending in a web-based interface.

## Architecture Description

The architecture consists of two main hardware units: the **Sensor Node** and the **Gateway Node**.

### Sensor Node

The Sensor Node is deployed near the river and includes an ultrasonic sensor and a temperature sensor connected to a microcontroller (ESP32). The ultrasonic sensor measures the distance from the sensor to the water surface, and the temperature sensor helps compensate for any environmental impact on the ultrasonic readings. The calculated water level (relative to the sensor) is transmitted via a LoRa RA-02 module to the Gateway Node. Each Sensor Node has a unique ID embedded in its data payload, allowing the backend to distinguish between multiple units. The frontend allows users to rename or label units (based on location) for easier identification.

### Gateway Node

The Gateway Node receives data from  Sensor Node using a LoRa module connected to another microcontroller. This microcontroller is also equipped with Wi-Fi and acts as a bridge, forwarding the received data to an MQTT broker over Wi-Fi using the MQTT protocol.

### Backend System

The backend consists of a FastAPI server that subscribes to the MQTT broker to receive incoming sensor data. The backend performs essential calculations such as determining the current water level relative to the "normal" level. Initially, users can set the normal level via the web interface after physically confirming it at the deployment site. Over time, the backend collects data and can compute moving averages or other statistical indicators to refine the definition of a normal level automatically.

The backend also compares the current water level to predefined thresholds. If the water level exceeds these thresholds, the system triggers real-time notifications to alert users. All sensor data, along with timestamps, sensor IDs, and calculated metrics, are stored in a database. This data serves as a historical log that can be used for further analysis, visualization, or improving prediction models in future iterations.

### Web Application


- View real-time water level data from each unit.
- Set or adjust the normal water level for each sensor.
- Receive alerts and notifications if the level exceeds safe limits.
- View historical data and trends using charts.

## Data Flow 

1. **Sensor Node** reads ultrasonic and temperature values.
2. Computes water level relative to sensor.
3. Sends data (including sensor ID) via LoRa.
4. **Gateway Node** receives LoRa data and forwards it via MQTT.
5. **Backend (FastAPI)** receives MQTT data, processes it, stores it, and sends alerts.
6. **Web App** displays real-time and historical data, allows configuration, and manages alerts.



## Future Improvements

- Automatic detection and learning of normal levels using historical averages.
- Data analytics dashboards for visualizing long-term trends.
- Integration with flood prediction systems.




### [🛠 Circuit Diagrams and Assembled Circuits on Dot Board](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/wiki/Circuit-Diagrams-and-Assembled-Circuits-on-Dot-Board)

---
### 📐 Overview

The hardware of the **Smart River Water Level Monitoring & Alert System** consists of the following key components:

- **Ultrasonic Sensor (JSN-SR04T)** – Measures water level distance.
- **Temperature Sensor (DS18B20)** – Optional: used for environmental monitoring.
- **LoRa Modules (RA-02 433MHz)** – For long-range wireless communication.
- **ESP32 Boards** – One at the **Monitoring Unit (riverside)** and one at the **Gateway Unit (data receiver/cloud uplink)**.
- **3.7V 18650 Li-ion Rechargeable Batteries** 

The system operates on low power and is designed for **outdoor conditions** with **reliable communication** and **modular expandability**.

---

### Sensor Selection and Comparison

####  Ultrasonic Sensors

| Model             | Waterproof | Range     | Power Consumption | Notes                                  |
|------------------|------------|-----------|-------------------|----------------------------------------|
| **JSN-SR04T**     |  Yes     | 20–600 cm | Low               | Suitable for outdoor and submerged environments |
| HC-SR04          |  No      | 2–400 cm  | Low               | Very common but not waterproof         |
| A02YYUW          |  Yes     | 3–450 cm  | Low-Med           | Slightly better accuracy, not in Local market|
| MB7389 MaxBotix  | Yes     | 30–500 cm | Low               | Industrial-grade, expensive            |

> 📌 **Chosen**: `JSN-SR04T`  
>  Waterproof, long range, cost-effective, and easily available — ideal for riverside deployment.

---

###  Temperature Sensor

| Model      | Range             | Accuracy | Waterproof | Notes                          |
|------------|-------------------|----------|------------|--------------------------------|
| **DS18B20** | -55°C to +125°C   | ±0.5°C   | yes         | Digital output, reliable, commonly used |
| DHT11      | 0–50°C            | ±2°C     | no         | Very basic, less accurate       |
| DHT22      | -40°C to +80°C    | ±0.5°C   | no         | More accurate but not waterproof |

> 📌 **Chosen**: `DS18B20`  
>  Accurate, waterproof, 1-Wire interface simplifies cabling.

---

###  Communication Modules

#### LoRa Modules

| Model   | Frequency | Range               | Power | Notes                                |
|---------|-----------|---------------------|-------|--------------------------------------|
| **RA-02** | 433 MHz  | Up to 10 km (LOS)  | Low   | Low-power, long-range, widely used   |
| RFM95   | 868/915 MHz | Up to 15 km        | Low   | Similar functionality, regional variants |
| HC-12   | 433 MHz  | ~1 km               | Low   | Easier setup but shorter range       |

> 📌 **Chosen**: `RA-02`  
>  Matches region, provides long-range and reliable communication.

---

###  Microcontroller Boards

| Model         | Cores     | Wireless           | GPIOs | Power     | Notes                            |
|---------------|-----------|--------------------|-------|-----------|----------------------------------|
| **ESP32**     | Dual-core | Wi-Fi + Bluetooth  | 30+   | Moderate  | Rich peripheral support          |
| ESP8266       | Single-core | Wi-Fi           | 17    | Low       | Limited GPIO, no Bluetooth       |
| STM32 (Blue Pill) | Single-core | No         | 37    | Low       | Needs external communication modules |
| Arduino Uno   | Single-core | No              | 14    | Moderate  | Limited for complex apps         |

> 📌 **Chosen**: `ESP32 (for both unit and gateway)`  
>  Integrated wireless, more GPIOs, better sleep modes, and expandable through PlatformIO.

---

###  Power Source

- **Monitoring Unit**: Powered via battery + solar (planned future addition)
- **Gateway Unit**: Powered via wall adapter or USB power

---

# Sensor Unit Components
```
# Main Modules
- JSN-SR04T Ultrasonic Sensor – Measures water level (waterproof).
- ESP32 Board – Controls sensors & communication.
- DS18B20 Temperature Sensor – Monitors environment temperature.
- RA-02 LoRa Module – Long range communication with gateway.

# Power Supply
- 2 × 3.7V 3500mAh 18650 Li-ion Batteries – Rechargeable, portable.
- LM2596S Buck Converter – Regulates battery voltage for ESP32 & modules.

# Connectivity
- RF 433MHz Antenna – Extends LoRa signal range.
- IPEX to RP-SMA Cable – For connecting antenna to LoRa module.
- 2-pin JST Connectors & Wires – Modular and reliable wiring.
# Prototyping
- Dot Board & Female Headers – For assembling circuit.
```
---
# Gateway Unit Components
```
# Main Modules
- ESP32 Board – Handles LoRa communication & sends data via Wi-Fi + MQTT.
- RA-02 LoRa Module – Receives sensor node data.

# Connectivity
- RF 433MHz Antenna – Improves LoRa communication range.
- IPEX to RP-SMA Cable – Connects antenna to LoRa module.

# Prototyping
- Dot Board & Female Headers – For circuit assembly.
```
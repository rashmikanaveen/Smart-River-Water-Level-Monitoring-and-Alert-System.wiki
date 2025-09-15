
## [Circuit Diagrams and Assembled Circuits on Dot Board](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/wiki/Circuit-Diagrams-and-Assembled-Circuits-on-Dot-Board)

## [Components Selection and Comparison](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/wiki/Components-Selection-and-Comparison)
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

###  Power Source

- **Monitoring Unit**: Powered via battery + solar (planned future addition)
- **Gateway Unit**: Powered via wall adapter or USB power

---
###  Setup:
- **Board**: ESP32 DevKit
- **LoRa Module**: Ra-02 SX1278
- **Libraries**: RadioHead or LoRa.h
- **Connection**: SPI (MOSI, MISO, SCK, NSS, RESET, DIO0)

###  Wiring:
| ESP32 Pin | LoRa Module Pin |
|-----------|-----------------|
| 3.3V        | VCC             |
| GND       | GND             |
| 18        | SCK             |
| 23        | MOSI            |
| 19        | MISO            |
| 5         | NSS / CS        |
| 14        | RESET           |
| 26        | DIO0            |



<img src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/LoRaTest1.jpg?raw=true" alt="LoRa Receiver Setup" width="400"/> 

---
##  Test Case: LoRa Transmitter Test

###  Objective:
Verify that the ESP32-based LoRa transmitter is sending packets correctly.

[ View Transmitter  Code on GitHub](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/firmware/test-cases/LoRaTransmitter/LoRaTransmitter.ino)

###  Serial Monitor Output:
```
------------------------
Sending: Hello from RA02! Packet #1
Packet sent successfully
------------------------
Sending: Hello from RA02! Packet #2
Packet sent successfully
------------------------
Sending: Hello from RA02! Packet #3
Packet sent successfully
------------------------

```

---
##  Test Case: LoRa Receiver Test

###  Objective:
Verify that the ESP32 LoRa receiver is receiving packets and displaying them over Serial.




[ View Receiver Code on GitHub](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/tree/main/firmware/test-cases/LoRaReceiver)

###  Serial Monitor Output:

```
=== PACKET RECEIVED ===
Message: Hello from RA02! Packet #2
RSSI: -67 dBm
SNR: 10.50 dB
Packet Size: 26 bytes
=======================
=== PACKET RECEIVED ===
Message: Hello from RA02! Packet #3
RSSI: -68 dBm
SNR: 9.75 dB
Packet Size: 26 bytes
=======================

```



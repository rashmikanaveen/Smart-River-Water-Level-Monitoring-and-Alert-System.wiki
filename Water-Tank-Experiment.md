
To validate the functionality of the **sensor unit** and the **gateway unit**, the system was tested using a controlled environment with a **water tank** before river deployment.  

### Test Setup  
- **Power supply (sensor unit):** Battery pack (2 × 18650 cells + buck converter)  
- **Measurements:** Water level (ultrasonic sensor) + temperature  
- **Data transmission:** Sensor unit → LoRa → Gateway unit  
- **Data forwarding:** Gateway → MQTT broker  

### Observations  
-  Successful transmission of **real-time water level** and **temperature data**  
-  Gateway correctly published received data to the MQTT broker  
-  Stable operation with custom battery power unit  

### Supporting Evidence  

#### Sensor Unit in Tank  

<p float="left">
  <img  src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Water%20Tank%20Experiment/1.jpg" width="25%" />
  <img src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Water%20Tank%20Experiment/2.jpg" width="25%" />
</p>

---
#### Serial Monitor Output  


<p float="left">
  <img  src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Water%20Tank%20Experiment/Screenshot%201.png" width="45%" />
  <img src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Water%20Tank%20Experiment/Screenshot%202.png" width="45%" />
</p>




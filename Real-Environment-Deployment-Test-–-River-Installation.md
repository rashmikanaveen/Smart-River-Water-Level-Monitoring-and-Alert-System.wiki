

In this test, the complete sensor unit was installed near the river using a custom-built stand.  
The objective was to evaluate the performance of the system in a **real-world environment**, including:  

- Sensor data accuracy (water level & temperature)  
- Reliability of LoRa communication with the gateway  
- Data storage in the database  
- Data forwarding to the frontend dashboard  

---

### 📸 Setup Pictures


- prototype of sensor-unit with it's stand
<img src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Real%20Environment%20Deployment%20Test/unit.jpg" width="35%">

- pictures of the unit fixed in the river  
<p float="left">
  <img  src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Real%20Environment%20Deployment%20Test/unit%20fixed%20in%20the%20river%201.jpg" width="55%" />
  <img src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Real%20Environment%20Deployment%20Test/unit%20fixed%20in%20the%20river%202.jpg" width="31%" />
</p>

- Screenshot of database test data  
<img  src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Real%20Environment%20Deployment%20Test/database%20screenshot.png" width="100%" />


---

## Graphical Representation of Results

- Distance vs Time (water level relative to sensor)

<p float="left">
  <img  src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Real%20Environment%20Deployment%20Test/graphs/Distance_1.png" width="45%" />
  <img src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Real%20Environment%20Deployment%20Test/graphs/Distance_2.png" width="45%" />
</p>

- Temperature vs Time
<img src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Real%20Environment%20Deployment%20Test/graphs/Temp.png" width="50%">

- Distance & Temperature vs Time
<img src="https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Real%20Environment%20Deployment%20Test/graphs/Temp_DIstance.png" width="50%">

### Observations
- Sensor captured consistent water-level values.  
- LoRa successfully transmitted data to the gateway without interruption.  
- Database stored measurements correctly with timestamp, water level, temperature, and battery status.  
- Frontend reflected real-time values from the database.  

---



### Conclusion
The real environment deployment verified that the **end-to-end system works as intended**:
- Data successfully flows from 
```
sensor → gateway → backend → frontend.
                      |
                   database

```  
 

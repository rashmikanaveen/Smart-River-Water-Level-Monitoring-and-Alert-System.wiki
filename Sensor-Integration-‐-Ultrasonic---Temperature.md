#  Sensor Integration – Ultrasonic + Temperature

##  Objective
Combine JSN-SR04T and DS18B20 sensors with ESP32 to collect both distance and temperature data in a single system.  
This helps improve **ultrasonic distance accuracy**, since the **speed of sound varies with temperature**.

---

##  Hardware Used

- ESP32 DevKit
- JSN-SR04T Waterproof Ultrasonic Sensor
- DS18B20 Temperature Sensor
- 4.7kΩ Pull-up Resistor (between VCC and data line of DS18B20)

---

##  Theory

> **Speed of Sound = 331.3 + (0.606 × T)** (m/s)  
> **Distance = (Duration × Speed of Sound) / 2**

Where `T` is the temperature in Celsius.

This ensures more accurate distance measurement, especially in outdoor conditions with temperature variations.

---




##  Photos / Setup

![setup](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/assets/Sensor%20Integration%20%E2%80%90%20Ultrasonic%20Temperature%20Test.png)
- Serial monitor output 
```
Temp: 29.56 °C	Distance: 24.29 cm
Temp: 29.50 °C	Distance: 343.07 cm
Temp: 29.56 °C	Distance: 344.85 cm
Temp: 29.56 °C	Distance: 447.69 cm
Temp: 29.56 °C	Distance: 344.38 cm
Temp: 29.50 °C	Distance (smoothed): 344.38 cm (reused)
```

---

##  Results

| Temperature (°C) | Duration (µs) | Distance (Raw) | Distance (Compensated) |
|------------------|----------------|-----------------|--------------------------|
| 20               | 3000           | 51.6 cm         | 51.5 cm                  |
| 30               | 3000           | 51.6 cm         | 52.4 cm                  |

---

##  Conclusion

Using **temperature compensation** improves accuracy of the ultrasonic readings.  
This is especially useful for **outdoor deployments** where environmental conditions can vary throughout the day.

[ View Full Code on GitHub](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/firmware/test-cases/Distance_Temperature_Together/Distance_Temperature_Together.ino)

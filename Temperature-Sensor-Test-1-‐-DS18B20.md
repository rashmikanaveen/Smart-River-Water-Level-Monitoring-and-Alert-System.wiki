#  Temperature Sensor Test 1 – DS18B20

##  Objective
Test the **DS18B20** temperature sensor using the ESP32 to verify correct readings and understand how to interface it in a digital one-wire configuration.

---

##  Hardware Used

- ESP32 DevKit
- DS18B20 Digital Temperature Sensor
- 4.7kΩ resistor (between VCC and data pin)
- Breadboard & jumper wires

---

##  Wiring Diagram

| DS18B20 Pin | Connects To   |
|-------------|----------------|
| VCC         | 3.3V of ESP32  |
| GND         | GND of ESP32   |
| DQ (Data)   | GPIO4 of ESP32 |
|             | + 4.7kΩ resistor between DQ and VCC |


```
         VCC (Red) ----+--------------------> ESP32 3.3V / 5V
                       |
                   [4.7kΩ]
                       |
DQ (Yellow) -----------+-------------------> ESP32 GPIO 4

GND (Black) -------------------------------> ESP32 GND
```
>  Note: DS18B20 works fine at 3.3V for ESP32 without external power.



---

##  Serial Monitor Output (Example)

```
Temperature: 27.50 °C
Temperature: 27.56 °C
Temperature: 27.50 °C
```

---


##  Results

- DS18B20 responds reliably and provides accurate readings.
- Sensor reacts to warmth (e.g., touch or warm air).
- Can be used for environmental temperature sensing or ultrasonic speed of sound compensation.

---

##  Troubleshooting

| Issue                        | Solution                                                   |
|-----------------------------|------------------------------------------------------------|
| Getting -127.00 °C          | Sensor not detected – check wiring & pull-up resistor     |
| Readings stuck/not updating | Ensure correct `delay()` and use `requestTemperatures()`  |
| No output at all            | Check serial monitor baud rate matches `Serial.begin()`   |

---

## Resources

- [DS18B20 Datasheet (Maxim Integrated)](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf)
- [OneWire Library GitHub](https://github.com/PaulStoffregen/OneWire)
- [DallasTemperature Library GitHub](https://github.com/milesburton/Arduino-Temperature-Control-Library)

---



##  [View Code on GitHub](https://github.com/rashmikanaveen/Smart-River-Water-Level-Monitoring-and-Alert-System/blob/main/firmware/test-cases/Temp_sensor/Temp_sensor.ino)

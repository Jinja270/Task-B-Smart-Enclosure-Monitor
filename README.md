# Task B: Smart Enclosure Environment Monitor and Alert System

## Level 1 (In Progress): Temperature Monitoring
Reads an NTC analog temperature sensor on pin `A1`, converts the ADC value to Celsius using the Beta equation (`BETA = 3950`), and displays the live reading on both the `128x64` SSD1306 OLED (`0x3C`) and the Serial Monitor.

### Components Used So Far
- Arduino Uno
- NTC Temperature Sensor (`wokwi-ntc-temperature-sensor`) on `A1`
- SSD1306 OLED Display (`board-ssd1306`) on `A4` (`SDA`) and `A5` (`SCL`)

### Simulation Screenshot
![Simulation](screenshots/simulation.png)

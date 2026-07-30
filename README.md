# Car-Speed-Detector-Using-Arduino
 *Arduino Uno-based Car Speed Detector* that measures the speed of passing vehicles using *IR sensors* and calculates their speed based on the time taken to travel a fixed distance. The system displays the measured speed on an LCD and can be used for educational purposes, traffic monitoring, and embedded systems projects.

## ✨ Features

- 🚘 Detects passing vehicles
- ⚡ Calculates vehicle speed in real time
- 📟 Displays speed on a 16x2 LCD (I2C)
- 🔴 Uses IR sensors for vehicle detection
- 🎯 Accurate measurement over a fixed distance
- 💡 Simple and low-cost implementation

## 🛠️ Components Used

- Arduino Uno
- 2 × IR Obstacle Sensors
- 16×2 LCD with I2C Module
- Jumper Wires
- Breadboard
- USB Cable
- Power Supply

## 🧰 Software

- Arduino IDE
- Embedded C / Arduino Programming Language

## ⚙️ How It Works

1. Two IR sensors are placed at a known distance apart.
2. When a vehicle crosses the first sensor, a timer starts.
3. When it crosses
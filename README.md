# PIR-Motion-Detection-System-Arduino
An Arduino UNO R4 WiFi based motion detection system using a PIR sensor, 16x2 I2C LCD, and buzzer for real-time intrusion detection and security alerts.
# 🛡️ PIR Motion Detection System

A smart motion detection system built using the **Arduino UNO R4 WiFi**, **PIR Motion Sensor**, **16x2 I2C LCD**, and **Buzzer**.

The system detects human movement using a Passive Infrared (PIR) sensor. When motion is detected, the Arduino immediately updates the LCD with a warning message and activates the buzzer to alert nearby people.

---

## ✨ Features

- 🚶 Human motion detection
- 📟 Real-time LCD status display
- 🔊 Audible buzzer alert
- ⚡ Fast response time
- 🔌 Simple wiring
- 📚 Beginner-friendly Arduino project
- 🏫 Perfect for science exhibitions and learning

---

## 🛠️ Hardware Used

- Arduino UNO R4 WiFi
- HC-SR501 PIR Motion Sensor
- 16x2 LCD with I2C Module
- Active Buzzer
- Breadboard
- Jumper Wires
- USB Cable

---

## 🔌 Wiring

### PIR Sensor

| PIR Pin | Arduino |
|----------|----------|
| VCC | 5V |
| GND | GND |
| OUT | D2 |

### LCD

| LCD Pin | Arduino |
|----------|----------|
| VCC | 5V |
| GND | GND |
| SDA | SDA |
| SCL | SCL |

### Buzzer

| Buzzer | Arduino |
|---------|----------|
| + | D3 |
| - | GND |

---

## ⚙️ How It Works

1. The PIR sensor monitors movement.
2. When motion is detected, it sends a HIGH signal to the Arduino.
3. The Arduino displays **"Motion Detected!"** on the LCD.
4. The buzzer sounds to alert nearby users.
5. When no motion is detected, the LCD returns to **"System Ready"**.

---

## 📂 Software

- Arduino IDE
- C++
- Wire Library
- LiquidCrystal_I2C Library

---

## 📸 Project Preview

> Add photos of your circuit here.

---

## 🎥 Demo

> Add a YouTube video or GIF here.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Made with ❤️ by **Prahan**

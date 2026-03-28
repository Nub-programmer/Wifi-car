# AxonBot v1.0 🏎️

A WiFi-controlled robot car powered by the ESP32 and L298N Motor Driver. Developed as part of the **AxonInnova** open-source initiative.

## 🚀 Features
- **WiFi Access Point Mode:** No router needed; connect directly to the car.
- **Web-Based Controller:** Control the car via any browser on your smartphone.
- **Low Latency:** Responsive control via a lightweight HTTP server.

## 🛠️ Hardware Components
- ESP32 Development Board
- L298N Dual H-Bridge Motor Driver
- 2x BO Motors & Wheels
- 2WD Robot Chassis
- Power source (USB for testing or 7.4V-9V Battery)

## 🔌 Pinout Reference
| ESP32 | L298N |
|-------|-------|
| GPIO 12 | IN1 |
| GPIO 13 | IN2 |
| GPIO 14 | IN3 |
| GPIO 27 | IN4 |
| GND | GND |

## 💻 Setup Instructions
1. Install the ESP32 board in your Arduino IDE.
2. Flash the provided `.ino` file to your board.
3. Power the ESP32 and connect your phone to the WiFi network: **AxonBot_WiFi**.
4. Navigate to `192.168.4.1` in your browser.
5. Drive!

------

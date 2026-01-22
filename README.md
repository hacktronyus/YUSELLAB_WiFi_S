# 🛰️ YUSELLAB_WiFi_S
**Handheld Network Analyzer & WiFi Monitoring System**

YUSELLAB_WiFi_S is a professional firmware for ESP32 that transforms a simple microcontroller into a handheld network analysis tool. 

## ⚡ Features
- **YUSELLAB OS Boot Engine:** Graphical startup sequence.
- **Async Scanning:** Real-time discovery without UI lag.
- **Deep Insight:** View BSSID, RSSI, Channel, and Security details.

## 🔌 Hardware Setup (Wiring)
| Component Pin | ESP32 GPIO | Description |
| :--- | :--- | :--- |
| **OLED SCL** | **GPIO 22** | I2C Clock |
| **OLED SDA** | **GPIO 21** | I2C Data |
| **NEXT BTN** | **GPIO 14** | Navigation (Connect to GND) |
| **SELECT BTN** | **GPIO 12** | Action (Connect to GND) |

## 📥 Installation
1. Download `YUSELLAB_WiFi_S.bin` from the [Latest Release](https://github.com/yusellab/YUSELLAB_WiFi_S/releases/latest).
2. Use the official **Espressif Flash Download Tool**: [Download Here](https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html).
3. Connect your ESP32 and flash the `.bin` file at address `0x0`.

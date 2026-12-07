# 🏠 Domitix — Smart House Automation System

**Domitix** is an IoT smart home project built around an **ESP32 microcontroller** and a **PHP web application**. The goal is simple: give you a single, straightforward web dashboard to monitor and control everyday home essentials—from lights and door locks to indoor temperatures and power usage.

---

## ✨ What It Does

* **💡 Smart Lighting:** Toggle and manage your household lights right from the web dashboard.
* **🚪 Door Control & Keypad Access:** Lock or unlock doors remotely via the ESP32, or use a physical keypad at the door for local entry.
* **🔔 Smart Doorbell:** Built-in doorbell alerts integrated directly into your home system.
* **🌡️ Temperature Monitoring:** Keep an eye on indoor climate conditions using connected temperature sensors.
* **⚡ Electricity Tracking:** Monitor real-time household power consumption so you know how much energy you're using.
* **🌐 All-in-One Web Dashboard:** Everything connects through a lightweight PHP interface, bridging your physical ESP32 hardware with an easy-to-use browser control panel.

> *Note: The architecture diagram outlines the core logical components—exact wiring and communication protocols can be adapted depending on your specific hardware setup.*

---

## 🚀 Getting Started

### What You'll Need
* An **ESP32** development board
* Your required sensors, relays, and electronic components (lights, keypad, temperature sensor, etc.)
* An IDE for flashing the ESP32 (like Arduino IDE or PlatformIO)
* A **PHP-compatible web server** (e.g., Apache/Nginx, XAMPP, or Laragon) and any supporting database/messaging services used in your setup
* A standard web browser

### 1. Clone the Project
Grab the code from GitHub and jump into the project folder:
```bash
git clone [https://github.com/Lynexaaa/domitix-smart-house.git](https://github.com/Lynexaaa/domitix-smart-house.git)
cd domitix
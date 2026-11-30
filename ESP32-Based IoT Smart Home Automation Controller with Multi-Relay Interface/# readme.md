# ESP32-Based Alexa-Enabled Smart Home Automation System

An IoT-based smart home automation PCB designed using **ESP32**, enabling wireless control of home appliances through Wi-Fi and Amazon Alexa voice commands.

## 📌 Project Overview

This project focuses on developing a dedicated PCB for smart home automation. The ESP32 microcontroller acts as the main controller, receiving wireless commands and controlling multiple home appliances through relay switching circuits.

The system is designed to support Amazon Alexa integration, allowing users to operate connected appliances using voice commands.

The PCB integrates power regulation, USB-to-serial communication, relay driver circuits, and multiple relay outputs into a single hardware platform.

## ✨ Key Features

- **Amazon Alexa Compatibility:** Voice-controlled appliance switching through Alexa integration.
- **Wi-Fi Connectivity:** Wireless communication using ESP32.
- **Multi-Channel Relay Control:** Independent control of multiple electrical appliances.
- **USB Programming Interface:** USB-to-serial communication using CH340C.
- **Voltage Regulation:** AMS1117-3.3V voltage regulator.
- **Relay Driver Circuit:** Transistor-based relay switching.
- **Optocoupler Isolation:** Optocoupler-based control interface.
- **Custom PCB Design:** Schematic capture, PCB routing, and 3D visualization using KiCad.

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| ESP32-WROOM Module | Main microcontroller and Wi-Fi connectivity |
| CH340C | USB-to-serial communication |
| AMS1117-3.3V | Voltage regulation |
| PC817 | Optocoupler interface |
| BC547 | Relay driver transistor |
| SRD-05VDC-SL-C | 5V relay switching |
| 1N4007 | Flyback protection |
| Resistors and Capacitors | Circuit protection and signal conditioning |
| USB Type-C Connector | USB interface |
| Status LEDs | Visual indication |

## 🔌 System Architecture

```text
       Amazon
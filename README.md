# Dual-Channel RS485-to-WiFi Gateway

A custom hardware gateway designed to interface industrial RS485/RS422 devices with an ESP32-S3-based WiFi system. The design features dual RS485 channels, galvanic isolation, robust power protection, USB-C programming, and industrial-grade surge protection.

## Overview

Industrial communication networks often rely on RS485 due to its long-distance capability and noise immunity. This project implements a dual-channel RS485-to-WiFi gateway that enables serial devices to communicate with an ESP32-S3 for wireless connectivity and data processing.

The design focuses on reliability and field deployment by incorporating galvanic isolation, surge protection, fail-safe biasing, reverse-polarity protection, and wide-input power support.

---

## Features

* Dual-channel RS485 interface
* ESP32-S3 based controller
* One isolated RS485 channel using ISO1500
* TVS protection on communication lines
* Fail-safe biasing and termination network
* USB-C programming interface
* Status LEDs for debugging and monitoring
* Dedicated test points for validation
* Wide input voltage range (12V–40V DC)
* Reverse-polarity protection
* Polyfuse over-current protection
* ESD protection
* Screw-terminal field connections

---

## Hardware Architecture

### Controller

* ESP32-S3-WROOM-1
* Dual UART interfaces
* WiFi connectivity
* USB-C programming support

### RS485 Interface

#### Channel 1 (Isolated)

* ISO1500 isolated RS485 transceiver
* MEE1S0303SC isolated DC-DC converter
* Galvanic isolation between field bus and MCU

#### Channel 2 (Non-Isolated)

* SP3485 RS485 transceiver
* Half-duplex communication
* UART-to-RS485 conversion

### Bus Protection

* TVS diode protection on both channels
* 120Ω termination resistor
* 560Ω pull-up and pull-down fail-safe biasing network

### Power System

Input:

* 12V / 24V DC barrel jack
* Supports up to 40V input

Protection:

* Polyfuse current protection
* AO3401A PMOS reverse-polarity protection
* Zener surge protection

Regulation:

* TPS54360 buck converter (12–40V → 5V)
* AMS1117-3.3 LDO (5V → 3.3V)

---

## Design Highlights

* Industrial communication interface with isolated and non-isolated channels
* Robust power subsystem suitable for field deployment
* Modular architecture for future protocol expansion
* Easy debugging through onboard LEDs and test points
* Improved usability by replacing DB9 connectors with screw terminals

---

## Applications

* Industrial monitoring systems
* Building automation networks
* PLC communication gateways
* SCADA integration
* Modbus/RS485 device interfacing
* IoT edge gateways

---

## Tools Used

* KiCad 9.0
* ESP32-S3
* ISO1500
* SP3485
* TPS54360
* AMS1117-3.3

---

## Future Improvements

* Modbus RTU support
* MQTT integration
* Web-based configuration dashboard
* OTA firmware updates
* Ethernet connectivity
* Multi-drop network diagnostics

---

## Author

Aayush Sardana
B.Tech Instrumentation and Control Engineering
Dr. B.R. Ambedkar National Institute of Technology, Jalandhar

# Võ Quang Vinh

I write C/C++ firmware for connected devices and build Android apps in Kotlin. I study IoT at the Posts and Telecommunications Institute of Technology (PTIT) and work part-time as an Embedded & IoT Engineering Intern at SATY.

## BreathSense · Top 20 teams at IoT Challenge 2026

Our team built a wearable that detects coughs on a Silicon Labs EFR32MG26. The first TensorFlow Lite Micro model distinguishes coughs from sneezes, speech and background sounds. Only a detected cough triggers the second model, which classifies it as dry, wet or uncertain. The device sends event summaries over Bluetooth Low Energy (BLE) and queues them when the connection drops.

FPT and Silicon Labs selected our team for the **Product Development Phase** of IoT Challenge 2026.

[Explore the firmware](https://github.com/VinhQV/BreathSense_xG26_Firmware) · [Audio inference](https://github.com/VinhQV/BreathSense_xG26_Firmware/blob/main/breathsense_ai_live.cc) · [BLE transport](https://github.com/VinhQV/BreathSense_xG26_Firmware/blob/main/breathsense_ble_tx.c)

## Other selected projects

| Project | How it works |
| --- | --- |
| [Sleep Monitor](https://github.com/VinhQV/Sleep-Monitor-App) | Placing an RFID card on a reader starts a sleep session. The Kotlin app shows sleep history alongside temperature, humidity and light readings from an ESP32-S3. |
| [SmartCart](https://github.com/VinhQV/Smart-Cart-Retail-Raspberry-Pi) | A time-of-flight sensor triggers image analysis on a Raspberry Pi. Two cameras capture the basket and its rim so the system can cross-check item changes before updating the cart. |
| [E-Nanny Smart Baby Monitor](https://github.com/VinhQV/E-Nanny-SmartBabyMonitor) | An ESP32-S3 detects crying locally. An STM32 controls lullabies and cradle motion, while a ThingsBoard dashboard displays room conditions. |
| [Project Intern](https://github.com/VinhQV/Project-Intern) | STM32 and ESP32 firmware examples covering [automatic watering](https://github.com/VinhQV/Project-Intern/tree/main/Automatic_Water_Pump), sensor sampling and [UART communication](https://github.com/VinhQV/Project-Intern/tree/main/UART_Link_STM32_ESP32). |

## Engineering experience

**SATY · December 2025 – Present**

In my first year at SATY, I developed and tested STM32 and ESP32 firmware, traced communication issues on UART, SPI and I²C buses, and built ThingsBoard dashboards for sensor data. I also helped design schematics and route PCBs in Altium Designer.

**PTIT** awarded me a certificate of merit for active participation in student research during the 2025–2026 academic year.

[LinkedIn](https://www.linkedin.com/in/voquangvinh-ptit/) · [Email](mailto:voquangvinh.ptit@gmail.com)

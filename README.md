# 📦 Arduino GIGA R1 WiFi — System Overview

<p align="center">
  <img src="https://docs.arduino.cc/static/30097f36ef2081ff2e19c29dfcab3f77/image.svg" width="450"/>
</p>

---

## 🚀 Features

## 🧠 Microcontroller

| Feature      | Specification                                                          |
| ------------ | ---------------------------------------------------------------------- |
| 🧩 MCU       | [STM32H747XIH6](https://www.st.com/resource/en/datasheet/stm32h747ag.pdf)                                                          |
| 🔵 Core M7   | Arm® Cortex®-M7, 32-bit, up to 480 MHz, double-precision FPU, L1 cache |
| 🟢 Core M4   | Arm® Cortex®-M4, 32-bit, up to 240 MHz, FPU                            |
| ⚙️ DSP       | Full DSP instruction set                                               |
| 🛡️ Security | Memory Protection Unit (MPU)                                           |

---

## 📡 Connectivity

| Feature      | Specification                                     |
| ------------ | ------------------------------------------------- |
| 📶 Module    | Murata® 1DX Wi-Fi® / Bluetooth®                   |
| 🌐 Wi-Fi     | 802.11b/g/n up to 65 Mbps                         |
| 📡 Bluetooth | BLE v5.x (Cordio stack), BLE v4.2 (Arduino stack) |
| 📡 Antenna   | Micro U.FL external antenna connector             |

---

## 💾 Memory

| Component      | Specification                   |
| -------------- | ------------------------------- |
| 🧠 STM32H747XI | 2 MB Flash / 1 MB RAM           |
| ⚡ NOR Flash    | [AT25SF128A-MHB-T](https://www.mouser.es/datasheet/3/1166/1/REN_AT25SF128A-168P_DST_20241112.pdf) — 16 MB (QSPI) |
| 🧩 SDRAM       | AS4C4M16SA — 8 MB               |

---

## 🔌 I/O

### 📊 Digital / Analog

| Feature          | Value                   |
| ---------------- | ----------------------- |
| 🔌 Digital I/O   | 76 pins                 |
| 📥 Analog inputs | 12 pins                 |
| ⚡ PWM            | 13 outputs              |
| 🎚️ DAC          | 2 outputs (DAC0 / DAC1) |

---

### ⚡ Power / Voltage

| Feature           | Specification      |
| ----------------- | ------------------ |
| 🔋 Logic level    | 3.3V               |
| ⏰ VRTC            | RTC backup support |
| 🔘 OFF pin        | Power control      |
| 🔌 VIN            | 6–24V input        |
| ⚡ Current per pin | 8 mA               |

---

## 🔗 Communication Interfaces

| Bus     | Count                                |
| ------- | ------------------------------------ |
| 📡 UART | 4×                                   |
| 🔷 I2C  | 3×                                   |
| ⚫ SPI   | 2×                                   |
| 🚗 CAN  | 1× *(requires external transceiver)* |

---

## 🔐 Security

| Component         | Specification     |
| ----------------- | ----------------- |
| 🔐 Secure Element | [ATECC608A-MAHDA-T](https://ww1.microchip.com/downloads/aemDocuments/documents/SCBU/ProductDocuments/DataSheets/ATECC608A-CryptoAuthentication-Device-Summary-Data-Sheet-DS40001977B.pdf) |

---

## 🔌 USB

| Feature           | Specification  |
| ----------------- | -------------- |
| 🖥️ USB Host      | USB 2.0 Type-A |
| 🔌 USB Device     | USB-C®         |
| 🧑‍💻 Programming | Via USB-C      |
| 🧩 HID            | Supported      |

---

## 📷 / 🎧 Connectors

| Interface   | Details                               |
| ----------- | ------------------------------------- |
| 📷 Camera   | 20-pin Arducam connector              |
| 🖥️ Display | D0N, D0P, D1N, D1P, CKP, CKN, D68–D75 |
| 🎧 Audio    | DAC0, DAC1, A7                        |
| 🔧 Debug    | JTAG connector                        |

---

## 🧩 System Notes

* 🧠 High-performance embedded + UI platform
* 📌 Ideal for:

  * HMI dashboards
  * IoT gateways
  * Edge control systems
  * Multimedia real-time interfaces

---

## 📌 Pinout

<img width="900" alt="pinout_1" src="https://github.com/user-attachments/assets/eec14cb7-e681-48cc-94eb-e43079d5c05f" />

## 📌 Board Summary

> Arduino® GIGA R1 WiFi combines a dual-core STM32H747 system with Wi-Fi/BLE connectivity and a full HMI-oriented I/O set, targeting advanced embedded applications requiring graphics, networking, and real-time control.

---

## 🧭 Boot Flow

```mermaid
flowchart TD
    start([🔌 Boot / Reset]) --> splash1[📺 Splash Screen logo 🕒 3s]
    splash1 --> splash2[📺 Splash Screen Progress Bar]

    splash2 --> diag_net{Configuration Available?}

    diag_net -- No --> ap_portal["📡 Captive Portal Enabled<br/>SSID: Arduino GIGA R1 WiFi<br/>🔵 Initializing..."]
    ap_portal --> web_save["🌐 User saves configuration via web"]
    web_save --> save_reboot["💾 KVStore save + reset trigger<br/>🔄 NVIC_SystemReset()"]
    save_reboot --> start

    diag_net -- Yes --> wifi_init["📶 WiFi.begin<br/>📊 Progress: 10% → 50%"]
    wifi_init --> wifi_status{Wi-Fi Connected?}

    wifi_status -- No --> ap_error["⚠️ AP Server started<br/>🔴 Error: Unable to connect"]
    ap_error --> web_save

    wifi_status -- Yes --> mqtt_init["🔒 MQTT connection<br/>📊 Progress: 60% → 80%"]
    mqtt_init --> ntp_init["🕒 NTP sync<br/>📊 Progress: 80% → 100%"]
    ntp_init --> main_ui["🖥️ Main dashboard active"]
```

---

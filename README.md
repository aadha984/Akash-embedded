<h1 align="center">Hi, I'm Akash P 👋</h1>
<h3 align="center">Embedded Software Engineer | Automotive Systems | ARM · CAN · Embedded Linux</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/akash-p-1294a12b3/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <img src="https://img.shields.io/badge/Open%20to%20Work-Automotive%20Embedded-brightgreen?style=for-the-badge" alt="Open to Work"/>
  <img src="https://img.shields.io/badge/Location-India%20(Relocatable)-orange?style=for-the-badge" alt="Location"/>
</p>

---

## 👨‍💻 About Me

I'm an embedded software engineer trained at **Vector India, Bengaluru** in advanced automotive embedded systems.
My focus is **bare-metal firmware**, **automotive communication protocols**, and **Embedded Linux** — the stack that powers ECUs, ADAS systems, and body electronics.

- 🔧 **Currently:** Vocational Instructor at PM SHRI Kendriya Vidyalaya, teaching embedded electronics while actively seeking my first full-time embedded/automotive role
- 🎯 **Target roles:** Embedded Firmware Engineer · Automotive Software Engineer · ECU Developer
- 📍 **Based in** Kerala, India — open to relocation anywhere in India
- 🎓 **B.Tech ECE** — APJ Abdul Kalam Technological University (KTU), 2024

---

## 🛠️ Technical Stack

### Languages
![Embedded C](https://img.shields.io/badge/Embedded%20C-Expert-blue?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-Strong-blue?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-Intermediate-yellow?style=flat-square&logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/Shell%20Scripting-Intermediate-yellow?style=flat-square&logo=gnubash&logoColor=white)

### Automotive & Embedded Protocols
![CAN](https://img.shields.io/badge/CAN%202.0B-✓-success?style=flat-square)
![SPI](https://img.shields.io/badge/SPI-✓-success?style=flat-square)
![I2C](https://img.shields.io/badge/I2C-✓-success?style=flat-square)
![UART](https://img.shields.io/badge/UART-✓-success?style=flat-square)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP%20%26%20Sockets-✓-success?style=flat-square)

### Platforms & Tools
![ARM](https://img.shields.io/badge/ARM7%20LPC2129-✓-informational?style=flat-square)
![ARM Cortex](https://img.shields.io/badge/ARM%20Cortex--M-✓-informational?style=flat-square)
![Embedded Linux](https://img.shields.io/badge/Embedded%20Linux-✓-informational?style=flat-square)
![RTOS](https://img.shields.io/badge/RTOS%20(RTX)-✓-informational?style=flat-square)
![Keil](https://img.shields.io/badge/Keil%20uVision-✓-informational?style=flat-square)
![Proteus](https://img.shields.io/badge/Proteus-✓-informational?style=flat-square)

---

## 🚗 Featured Project — CAN Reverse Parking Assistant

> **Interrupt-driven dual-node parking system built entirely from bare metal on LPC2129 ARM7 MCUs**

```
┌─────────────────────┐     CAN 2.0B @ 500kbps     ┌──────────────────────┐
│      NODE A          │◄──────────────────────────►│       NODE B          │
│   (Alert Node)       │                            │   (Sensor Node)       │
│                      │  ──── RTR Frame ────►      │                       │
│  • 15ms Timer ISR    │                            │  • HC-SR04 Ultrasonic │
│  • LED / Buzzer      │  ◄─── Distance Data ────   │  • Timer Capture      │
│  • Adaptive Alerts   │                            │  • Echo Measurement   │
└─────────────────────┘                            └──────────────────────┘
         │
         ▼
  < 20 cm  →  Continuous beep  🔴
  20–50 cm →  Fast beep        🟠
  50–100cm →  Slow beep        🟡
  > 100 cm →  Silent           🟢
```

**Key technical details:**
- CAN 2.0B configured at register level — no HAL, no abstraction layer
- RTR frame handshake: Node A requests, Node B responds with distance
- Hardware timer ISR for precise 15 ms scheduling
- Robust timeout handling when Node B response is lost
- Tools: Embedded C · Keil uVision · Proteus simulation

📁 See repo: [`can-parking-assistant`](./can-parking-assistant)

---

## 📂 Repositories

| Repo | Description | Stack |
|------|-------------|-------|
| [`can-parking-assistant`](./can-parking-assistant) | Dual-node CAN reverse parking system on LPC2129 | Embedded C · CAN · ARM7 |
| [`embedded-protocols-lab`](./embedded-protocols-lab) | Register-level SPI, I2C, UART, CAN examples | Embedded C · ARM7 |
| [`embedded-linux-notes`](./embedded-linux-notes) | Shell scripts, socket programs, driver concepts | C · Linux · Bash |

---

## 🎓 Training & Education

| | |
|--|--|
| 🏢 **Vector India, Bengaluru** | Advanced Embedded Systems · Nov 2024 – Jul 2025 |
| 🎓 **KTU** | B.Tech Electronics & Communication Engineering · 2020–2024 |

**Vector India curriculum covered:**
C/C++ · Embedded C · ARM Cortex-M · Embedded Linux · CAN/SPI/I2C/UART · RTOS (RTX) · TCP/IP · Device Drivers · Keil uVision · Proteus

---

## 📬 Get in Touch

I'm actively looking for my first full-time embedded/automotive software engineering role.
If you're hiring or know of relevant openings, I'd love to connect.

<p align="center">
  <a href="https://www.linkedin.com/in/akash-p-1294a12b3/">
    <img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=akash-embedded&color=1F4E79&style=flat-square" alt="Profile views"/>
</p>

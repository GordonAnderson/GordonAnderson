# Gordon Anderson — GAA Custom Electronics 🔬

Welcome! I design and build scientific instrumentation, specialized embedded controllers, and custom hardware modules, with a primary focus on mass spectrometry and ion processing systems. 

This landing page serves as a structured directory to navigate my open-source frameworks, active modular firmware ecosystems, and host application utilities.

---

## 🚀 Core Frameworks & Libraries
The structural foundation shared across active embedded electronics engineering workflows.

*   **[GAACE_Core](https://github.com/GordonAnderson/GAACE_Core)** — Reusable, architecture-agnostic C++ infrastructure libraries forming the backbone of firmware deployment across multiple platforms (SAMD, ESP32, Teensy, and STM32).
*   **[GAACE PlatformIO Template](https://github.com/GordonAnderson/GAACE_Template)** — A standardized starter template for rapidly developing standalone hardware modules designed to hook into the core framework.
*   **[MIPS-Arduino](https://github.com/GordonAnderson/MIPS-Arduino)** — Legacy structural source libraries optimized for Arduino-centric environments.

---

## ⚡ MIPS Modular Power Supply Ecosystem
The Modular Intelligent Power Sources (MIPS) framework handles multi-channel instrumentation control.

### 🔳 Next-Generation Architecture
*   **[MIPS Rev 6.0 Firmware](https://github.com/GordonAnderson/MIPS_Rev6)** *(In Development)* — Ground-up architecture migration to the **STM32H743** (Cortex-M7 running at 440 MHz). Built entirely natively using **STM32Cube (HAL/LL)**, decoupling completely from the legacy Arduino framework for blazing fast execution timing.

### ⚗️ Active & Production Firmware
*   **[MIPS Controller](https://github.com/GordonAnderson/MIPS)** — High-performance firmware running the standard MIPS instrument ecosystem on the Arduino Due (SAM3X8E ARM Cortex-M3 @ 84MHz), managed via PlatformIO. 
*   **[TWave Reverser](https://github.com/GordonAnderson/TWave_Reverser)** — Firmware explicitly designed for the TWave Reverser module, adding natively configured support for SLIM (Structures for Lossless Ion Manipulation) platforms to control dynamic, directional ion routing.
*   **[FETpulser](https://github.com/GordonAnderson/FETpulser)** — Specialized auxiliary firmware optimized for fine-tuned control over high-speed FET pulsing stages.

---

## 💻 Host Applications & Tooling
Software interfaces designed to monitor, map, and interact with the physical instrumentation hardware.

*   **[MIPS_QT6](https://github.com/GordonAnderson/MIPS_QT6)** — Main desktop host application for the MIPS system, built on the C++ Qt6 multi-threaded UI application framework.
*   **[MIPS-Python-Host-app](https://github.com/GordonAnderson/MIPS-Python-Host-app)** — Next-gen alternative version of the host utility written entirely in Python, establishing long-range cross-platform accessibility.

---

## 📡 Specialized Hardware Projects
Custom designs mapping unique RF and radio utility hardware.

*   **[RemoteKeyer](https://github.com/GordonAnderson/RemoteKeyer)** — Complete physical system designs mapping out local and remote hardware integration layout.
*   **[ICOM.py](https://github.com/GordonAnderson/ICOM.py)** — Lightweight Python-based transceiver interface utility for localized CAT passthrough and control.

---

## 🛠️ Tech Stack & Tooling

| Category | Technologies |
| :--- | :--- |
| **Languages** | C++, C, Python, Assembly, SystemVerilog |
| **Frameworks**| STM32Cube (HAL/LL), Qt6, PlatformIO, Arduino |
| **Hardware Tools** | KiCad, Xilinx Vivado / Vitis, Logic Analyzers |
| **CI/CD** | GitHub Actions (Cross-platform builds & code-signing) |

📫 **Connect & Business Inquiries:** Find out more about custom hardware development at [GAAcustom.com](http://GAAcustom.com).

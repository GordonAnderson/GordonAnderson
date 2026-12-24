# Gordon Anderson — GAA Custom Electronics 🔬

Welcome! I design and build high-performance scientific instrumentation, specialized embedded controllers, and custom hardware modules tailored for mass spectrometry, ion mobility separation, and ion processing applications. GAACE instruments have been in service since 2014, at 47 institutions in more than 16 countries.

This profile serves as a structured dashboard to navigate active production firmware, next-generation architectures, standalone instrument platforms, and core infrastructure libraries.

---

## ⚡ MIPS Modular Power Supply Ecosystem
The Module Intelligent Power Supplies (MIPS) platform is a highly flexible, multi-channel instrumentation control architecture deployed globally across academic and industrial mass spectrometry research labs.

### 🎛️ Active Production Firmware
*   **[MIPS](https://github.com/GordonAnderson/MIPS)** — High-performance core firmware running the production MIPS instrument ecosystem on the Arduino Due (SAM3X8E ARM Cortex-M3 @ 84MHz), managed via PlatformIO.
*   **[IsolatedController](https://github.com/GordonAnderson/IsolatedController)** *(In Development)* — Firmware for a satellite MIPS controller that hosts up to two module cards and connects to the main MIPS controller over a fiber-optic isolated link, providing up to 5 kV of electrical isolation.

### 🧠 Smart Hardware Modules (Embedded Processors)
While managed by the central MIPS controller, several auxiliary hardware modules within the MIPS ecosystem utilize localized on-board processors to handle high-speed tasks, real-time calculations, and complex internal signaling:

*   **[FAIMSfb](https://github.com/GordonAnderson/FAIMSfb)** — Dedicated module firmware for managing High-Field Asymmetric Waveform Ion Mobility Spectrometry, utilizing flyback transformer technology to generate high-voltage RF waveforms.
*   **[RFdriver](https://github.com/GordonAnderson/RFdriver)** — Enables a MIPS system to drive two high-Q RF heads. Up to four modules can be combined in a single chassis to support 8 high-Q RF heads simultaneously.
*   **[ARB](https://github.com/GordonAnderson/ARB)** / **[ARB2](https://github.com/GordonAnderson/ARB2)** — Arbitrary Waveform Generator module firmware driving 8 separate output channels. Specialized variants feature dedicated TWave generation algorithms with advanced control profiles.
*   **[DualElec](https://github.com/GordonAnderson/DualElec)** — Firmware targeting the dual-channel electrometer input module interfaces.
*   **[IsolatedElectrometer](https://github.com/GordonAnderson/IsolatedElectrometer)** — Specialized floating electrometer module leveraging on-board DSP to significantly optimize signal-to-noise ratios.
*   **[HVpowerSupplyInterface](https://github.com/GordonAnderson/HVpowerSupplyInterface)** — Interface module allowing MIPS to seamlessly command, adjust, and monitor output parameters across a wide range of external high-voltage modules.
*   **[DCBswitch](https://github.com/GordonAnderson/DCBswitch)** — Integrates four ±250 V programmable power supplies and two high-speed FET switches, enabling MIPS to generate sub-microsecond high-voltage pulses.
*   **[LevelDet](https://github.com/GordonAnderson/LevelDet)** — High input impedance, high-voltage monitor designed to instantly notify the MIPS controller of threshold level changes for real-time reactive event handling.
*   **[PowerCtrl](https://github.com/GordonAnderson/PowerCtrl)** — Power control utility for MIPS motherboard configurations, allowing users to script customized hardware power-on sequences.
*   **[MIPSnet](https://github.com/GordonAnderson/MIPSnet)** — Firmware enabling wireless hardware modules to interface with MIPS, establishing wireless data transmission pipelines to the host software.
*   **[DMSDMS](https://github.com/GordonAnderson/DMSDMS)** — Firmware for the two modules of a DMSDMS (tandem differential mobility) system, controlled by MIPS or directly from a host computer over USB.

### 🔳 Next-Generation Architecture
*   **[MIPS_STM32](https://github.com/GordonAnderson/MIPS_STM32)** *(In Development)* — Firmware for the MIPS Rev 6.0 controller, moving the platform to the **STM32H743** (Cortex-M7 at 440 MHz). Built on native **STM32Cube (HAL/LL)** rather than Arduino, for more processing headroom and more precise hardware timing. The Rev 6.0 board is still being designed, so this firmware has not yet run on hardware.

---

## 🔬 Standalone Instruments (Embedded Microcontrollers)
Dedicated standalone scientific instruments engineered with integrated processors to drive localized control, waveform generation, and analytical workflows independently of a larger MIPS base chassis:

*   **[SLIMrev](https://github.com/GordonAnderson/SLIMrev)** *(Twave Reverser)* — Standalone module providing polarity/direction reversal for sets of TWave signals in any traveling-wave device, supporting voltage levels up to 100 Vpp. (Repository name retained; the product is now the Twave Reverser.)
*   **[FETpulser](https://github.com/GordonAnderson/FETpulser)** — Dual-output, high-speed FET pulser featuring a wireless configuration interface and user-programmable gate pulse generators.
*   **[RFgenerator](https://github.com/GordonAnderson/RFgenerator)** — Control firmware for dedicated standalone RF generators, engineered to drive ion funnels, TWave modules, ion guides, and related ion optics.
*   **[RFmega](https://github.com/GordonAnderson/RFmega)** — Specialized firmware for the RF Mega Generator, optimized to stable-drive highly capacitive and lossy experimental loads.
*   **[RemoteElectrometer](https://github.com/GordonAnderson/RemoteElectrometer)** — Multi-stage electrometer featuring a floatable remote measurement head that safely transmits low-current telemetry back to a base module for host system processing.
*   **[Astraea](https://github.com/GordonAnderson/Astraea)** — Next-generation waveform generation platform engineered explicitly for digital quadrupole and ion trap structures.
*   **[QUADdriver250V](https://github.com/GordonAnderson/QUADdriver250V)** — Embedded driver firmware managing high-voltage, FET-based rod driver networks for the Astraea system, supporting pulse waveforms up to ±250 V.
*   **[PulseValve](https://github.com/GordonAnderson/PulseValve)** — Fast-acting valve controller firmware optimized for gas pulsed valve timing injections within vacuum chambers.
*   **[MFT](https://github.com/GordonAnderson/MFT)** — Multi-Function TWave standalone system, providing a full-featured framework for independent TWave generation.
*   **[FAIMSrect](https://github.com/GordonAnderson/FAIMSrect)** — Rectangular FAIMS waveform driver.
*   **[FAIMSrecCtrl](https://github.com/GordonAnderson/FAIMSrecCtrl)** *(In Development)* — Controller firmware for the next-generation modular version of the rectangular FAIMS waveform generator, on a Teensy 4.0 with separate power supply and FET switch modules. Not yet run on hardware.
*   **[DMS](https://github.com/GordonAnderson/DMS)** — Firmware for the DMS (Differential Mobility Spectrometry) controller: RF drive, CV and bias electrodes, electrometer readout, and scheduled unattended scanning with on-board data logging.
*   **[DualLevelSensor](https://github.com/GordonAnderson/DualLevelSensor)** — Controller that watches two GAACE level sensors and drives a single trigger output from them. Runs without a host computer once configured.
*   **Digital vacuum gauge** — ESP32-S3 vacuum gauge built around a Posifa pressure sensor, with WiFi. Two versions: **[VacuumGuage](https://github.com/GordonAnderson/VacuumGuage)** for the LILYGO T-QT Pro and **[Vacuum-Gauge](https://github.com/GordonAnderson/Vacuum-Gauge)** for Waveshare displays.
*   **[GAACE Gateway](https://github.com/GordonAnderson/USBrepeater)** — Teensy 4.1 gateway that connects one computer to up to 8 USB serial instruments, adding Ethernet and its own command processor. (Repository name retained from the working name, USBrepeater.)
*   **[tof_zmod_system](https://github.com/GordonAnderson/tof_zmod_system)** — FPGA-based time-of-flight pulse tracking with sub-nanosecond timing, built on the Digilent Eclypse Z7 and a custom SYZYGY level-detection module.

---

## 💻 Host Applications & Tooling
Desktop client interfaces and scripts designed to map, command, and monitor active instrument hardware across automated testing profiles.

*   **[MIPS_QT6](https://github.com/GordonAnderson/MIPS_QT6)** — Flagship cross-platform desktop control framework built using C++ and multi-threaded Qt6 event environments.
*   **[MIPS_QT5](https://github.com/GordonAnderson/MIPS_QT5)** — The same application built with Qt 5.15, for Windows 7 and older versions of Windows 10.
*   **[pyMIPS](https://github.com/GordonAnderson/pyMIPS)** *(In Development)* — Python/Tkinter port of the MIPS host application. Early stage and not ready for production use; use MIPS_QT6 to run instruments.
*   **[Mover](https://github.com/GordonAnderson/Mover)** — Helper that lets ARB module firmware be updated from the MIPS host application over USB, with no programmer.
*   **[eagle_sch2pdf](https://github.com/GordonAnderson/eagle_sch2pdf)** — Converts EAGLE schematics to PDF without EAGLE installed, with a browser-based editor to move, edit, and add text.

---

## 🚀 Core Frameworks & Libraries
The modular infrastructure layer underlying my firmware repositories, prioritizing portable and abstract code reuse.

*   **[GAACE_Core](https://github.com/GordonAnderson/GAACE_Core)** — Reusable, architecture-agnostic C++ core libraries forming the foundation of firmwares across multiple hardware platforms (SAMD21, SAMD51, SAM3X8, ESP32, Teensy, and STM32).
*   **[GAACE_Script](https://github.com/GordonAnderson/GAACE_Script)** — Small bytecode virtual machine that runs control scripts downloaded from a host computer. No heap and no board-specific code in the core.
*   **[ArduinoThread](https://github.com/GordonAnderson/ArduinoThread)** — Cooperative multitasking scheduler for Arduino. A maintained fork of Ivan Seidel's library, with thread names, execution-time profiling, and `millis()` rollover protection.
*   **[Template](https://github.com/GordonAnderson/Template)** — A standardized PlatformIO starter template used to rapidly bootstrap new modules communicating with the MIPS host over USB serial or optional TCP/IP protocols.

---

## 📡 Specialized Hardware Projects
Targeted software wrappers and interface controllers managing auxiliary radio and custom communication equipment.

*   **[RemoteKeyer](https://github.com/GordonAnderson/RemoteKeyer)** — System layouts and firmware automating local/remote transmission keying parameters.
*   **[ICOM.py](https://github.com/GordonAnderson/ICOM.py)** — Python-based CAT control utility handling passthrough instructions for external HF transceivers.

---

## 📄 Licensing

I believe research instruments should outlive their documentation and their vendor. My firmware and host software have been public here since the beginning, and hardware designs are being published progressively. Where a repository has its own `LICENSE` file, that file governs. **Unless a repository states otherwise,** the defaults for the instrumentation projects above are:

| Asset type | License | SPDX identifier |
|---|---|---|
| Hardware design files (schematics, PCB, Gerbers, BOM) | CERN Open Hardware Licence v2 — Weakly Reciprocal | `CERN-OHL-W-2.0` |
| Firmware (runs on GAACE hardware) | MIT License | `MIT` |
| Host applications / portable software | GNU General Public License v3.0 or later | `GPL-3.0-or-later` |
| Documentation and manuals | Creative Commons Attribution 4.0 | `CC-BY-4.0` |

You may study, modify, manufacture, and distribute these designs — including commercially — subject to the terms of the applicable license. For hardware, that means publishing your modified **design files** under the same license if you distribute a product based on them; changes to the surrounding instrument do not have to be published.

**Trademarks are not licensed.** "GAA Custom Electronics," "GAACE," "MIPS," and "Astraea" are marks of GAA Custom Electronics, LLC. You may accurately state that your work is based on one of these designs; you may not use these names or the GAACE logo to identify your own product or to imply endorsement.

**A request, not a requirement:** if you're manufacturing these designs commercially, I'd appreciate hearing from you first.

If a design you need isn't published yet, or your institution requires a specific license identifier for procurement, get in touch — I'd rather have that conversation than have you go without. More on the approach at [gaacustom.com/open-source.html](https://www.gaacustom.com/open-source.html).

> **Note:** the amateur-radio projects (`RemoteKeyer`, `ICOM.py`) are personal work outside the GAACE product line; check each repository for its own terms.

---

📬 **Connect & Collaborative Engineering:** Explore custom configurations, design pipelines, and complete open-source instrumentation platforms at [gaacustom.com](https://www.gaacustom.com), or email [gaa@gaa-ce.com](mailto:gaa@gaa-ce.com).

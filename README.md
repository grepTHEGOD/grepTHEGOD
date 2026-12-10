<div align="center">

```
  __ _ _ __ ___ _ __  | |_| |__   ___    __ _  ___   __| |
 / _` | '__/ _ \ '_ \ | __| '_ \ / _ \  / _` |/ _ \ / _` |
| (_| | | |  __/ |_) || |_| | | |  __/ | (_| | (_) | (_| |
 \__, |_|  \___| .__/  \__|_| |_|\___|  \__, |\___/ \__,_|
    |_|        |_|                       |___/
```

**Software Engineer | Embedded Systems | Developer Tooling**

</div>

---

## About

I am a software engineer focused on low-level and embedded systems, working primarily in C, C++, and Assembly. My interests center on systems where correctness matters: version control, editors, and flight control.

- Building a flight controller for a VTOL tiltrotor RC jet on the ESP32-S3, with the control loop and mixer written from scratch.
- Developing a flight-log analysis pipeline that converts raw logs into oscillation spectra and step-response metrics, then uses an LLM to produce tuning recommendations.
- Developing **bro**, a version control system, and **broIDE**, a modal text editor.
- Studying kernel development and low-level systems design.

---

## Projects

| Project | Description | Status |
|---|---|---|
| **VTOL Flight Controller** | ESP32-S3 firmware for a tilting-rotor RC jet: rate and self-level PID control, a tilt-schedule mixer that blends hover and cruise control authority, CRSF receiver input, and buffered SD-card flight logging | Firmware written; bench testing next |
| **Flight-Log Analyzer** | Python tooling for oscillation (PSD) analysis, step-response metrics, tilt-transition quality, and LLM-generated tuning reports | Working on test data |
| **FC Carrier Board** | EasyEDA PCB for the ESP32-S3 DevKit, SPI IMU, microSD, receiver, and six servo/ESC outputs | Designed; not yet fabricated |
| **bro** | A version control system | Active development |
| **broIDE** | A vim-style modal editor | In daily use |

---

## Tech Stack

**Languages:** C, C++, C#, Assembly, Python, SQL

**Tools and infrastructure:** Arch Linux, Docker, QEMU, GDB, Make, LLVM, PlatformIO, EasyEDA, NumPy, SciPy, matplotlib

**Currently learning:** control systems, sensor fusion, VTOL flight dynamics, PCB design, kernel development

---

## Contact

Email: repio.yt96@gmail.com

<div align="center">

# Hi, I'm Ömer Faruk Döner 👋

**Senior Electrical & Electronics Engineering Student @ Karadeniz Technical University (KTÜ)**  
*Bridging Real-Time Embedded Systems & Power Electronics*

[![Email](https://img.shields.io/badge/Email-ofarukdoner%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ofarukdoner@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ofarukdoner63-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ofarukdoner63)
<!-- LinkedIn hesabın varsa aşağıdaki satırın başındaki ve sonundaki yorum işaretlerini kaldırıp linkini yapıştırabilirsin:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ömer%20Faruk%20Döner-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/KULLANICI_ADIN)
-->

</div>

---

### 🔧 About Me

I am a 4th-year Electrical & Electronics Engineering student at **Karadeniz Technical University (KTÜ)** with a strong interest in **real-time embedded firmware, power electronics, digital signal processing (DSP), and hardware design**.

Rather than relying solely on high-level abstractions, I focus on building hardware-verified engineering systems from the ground up — understanding clock trees, DMA architectures, analog signal conditioning, and industrial communication protocols at the register and peripheral level.

> **🇹🇷 Türkçe Özet:** Karadeniz Teknik Üniversitesi Elektrik-Elektronik Mühendisliği 4. sınıf öğrencisiyim. Gerçek zamanlı gömülü sistemler (STM32 / ESP32), güç elektroniği, sayısal sinyal işleme (DSP) ve donanım tasarımı alanlarında donanım üzerinde doğrulanmış, endüstriyel standartlara yakın projeler geliştirmeye odaklanıyorum.

---

### ⚡ Featured Project (In Active Development)

#### **Smart Power Quality Analyzer & Digital Protection Relay**
*Dual-MCU Real-Time Measurement, DSP & Hardware-in-the-Loop (HIL) Testbench*

- **STM32F401RE (Real-Time Measurement & Protection):**
  - ✅ **84 MHz HSE-PLL Clock Tree** & non-blocking `USART2` diagnostic telemetry.
  - ✅ **3.2 kHz Deterministic Sampling** via `TIM2 TRGO` → dual-channel `ADC1` + `Circular Ping-Pong DMA` (zero CPU polling overhead, exact 64 samples per 50 Hz cycle).
  - ✅ **Modular Analog Front-End (`afe.c/.h`)** with dynamic IIR DC-offset tracking and physical scaling.
  - 🔄 *Upcoming:* Cortex-M4F CMSIS-DSP (True RMS, $P/Q/S$, $\cos\varphi$, FFT/THD), IEC 60255 IDMT overcurrent protection, FreeRTOS task isolation, and Modbus RTU / CRC-16.
- **ESP32 DevKit V1 (HIL Signal Injector & SCADA Gateway):**
  - ✅ **Hardware DAC 50 Hz AC Waveform Injector** (`GPIO25`/`GPIO26`) generating synchronized voltage/current signals with inductive phase lag and potentiometer-controlled load scaling for safe benchtop HIL testing.
  - 🔄 *Upcoming:* Wi-Fi WebSocket live waveform & harmonic spectrum SCADA dashboard.
- **Hardware Documentation:** KiCad schematic & PCB design for isolated analog front-end and relay driver (*planned in final phase*).

---

### 🛠️ Technical Stack

| Area | Technologies & Tools |
| :--- | :--- |
| **Microcontrollers & Firmware** | `STM32 (Cortex-M4 / HAL)` · `ESP32` · `C` · `C++` |
| **Peripherals & Concepts** | `Clock Tree (HSE/PLL)` · `Timer-Triggered ADC` · `Circular DMA` · `UART` · `Interrupts (ISR)` |
| **Simulation & Engineering Tools** | `MATLAB / Simulink` · `STM32CubeIDE` · `VS Code (PlatformIO)` · `Git / GitHub` |
| **Currently Building & Learning** | `CMSIS-DSP (FFT/RMS)` · `FreeRTOS` · `Modbus RTU / CRC-16` · `KiCad (Schematic & PCB)` |

---

### 📫 Contact

I am open to **internship opportunities, graduation project collaborations, and entry-level roles** in Embedded Systems, Power Electronics, and Industrial Automation. Feel free to reach out via email!

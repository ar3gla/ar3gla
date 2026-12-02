# Alfredo Regla

**Computer Engineering Senior · CSULB**  
Embedded Systems · Hardware Characterization · Low-Level Firmware · ARM Cortex-M4

---

## About

Computer Engineering senior at California State University, Long Beach (GPA: 3.57 Major / 3.22 Cumulative) with experience spanning undergraduate research, embedded firmware, and circuit design. I work at the hardware-software boundary — writing low-level C firmware, designing circuits in KiCad, and interfacing directly with microcontroller peripherals.

Currently building a vehicle health platform as a Software Engineering Intern at LA-Tech.org, and serving as an Instructional Student Assistant in the CSULB Embedded Systems lab.

Outside of engineering, I love watching MMA and 70mm films.

---

## Experience

**Software Engineering Intern** · LA-Tech.org · Fall 2026 – Present  
Building *Roo*, a vehicle health platform that reads live OBD-II diagnostic data via ELM327 over CAN bus and decodes diagnostic trouble codes into readable vehicle health insights.

**Instructional Student Assistant** · CSULB Embedded Systems (Dr. Min He) · Spring 2026 – Present  
Developed AI-based tools for embedded systems education; ran lab demo sessions reviewing student code and verifying hardware demonstrations.

**Undergraduate Researcher** · Toor Lab, University of Iowa (Dr. Fatima Toor) · May – Aug 2026  
Calibrated a mid-infrared quantum cascade laser (QCL) gas sensor for trace N₂O detection at λ ≈ 4.55 µm. Produced calibration datasets and curve fits (Beer–Lambert and Bandara models, R² = 0.91–1.00). Results presented at the University of Iowa SROP Symposium and contributed to a manuscript in preparation.

---

## Skills

**Languages:** C · C++ · Verilog  
**Tools:** Keil µVision · KiCad · LTspice · PicoScope · Git  
**Lab Equipment:** Oscilloscope · Multimeter · Function Generator · Logic Analyzer · Soldering  
**Embedded:** PWM · FSM · GPIO · GPTM · SysTick · ADC · DAC · SSI · UART · I2C · SPI  

---

## Projects

### Othello+ — Reversi-ously Smart *(CECS 490A/B Senior Capstone · Selected for CSULB Senior Expo 2026)*
**Hardware & Firmware Lead**

Designed the full KiCad circuit schematic for an interactive Othello board integrating an 8×8 IR sensor array, TM4C123GXL MCU, 64 WS2812B addressable LEDs, and an ST7735R LCD. Reduced sensor interfacing from 64 GPIO pins to 16 by designing a MOSFET-driven matrix scanner that powers one row at a time and detects piece placement from the resulting voltage change. Implemented a Minimax AI opponent with Alpha-Beta Pruning (depth-6, ~1–2 s response time).

[View Repository](https://github.com/ar3gla/Othello---Capstone-Project)

---

### UART MCU Communication *(CECS 447)*
**Lead Programmer**

Dual-microcontroller UART communication system across 3 independent channels at 3 different baud rates with 3 operating modes: PC-to-PC communication, MCU-to-MCU synchronization, and independent LED control. Designed the FSM architecture for mode transitions using a ring buffer and interrupt handlers.

[View Repository](https://github.com/ar3gla/UART-Communcation)

---

### Space Invaders *(TM4C123 · SSI · ADC · SysTick · R-2R DAC)*
**Lead Programmer**

Real-time Space Invaders on the TM4C123 ARM Cortex-M MCU. Wrote a low-level SSI driver for the Nokia 5110 LCD for enemy and spaceship rendering at a stable refresh rate. Used ADC for game controls, SysTick/Timer 1 interrupts for game timing, and a 4-bit R-2R DAC for audio.

---

### WeatherQuest — IoT Weather Station *(CECS 447)*
CC3100 WiFi + TM4C123 fetching live weather from openweathermap.org and displaying on an ST7735R SPI LCD.

[View Repository](https://github.com/ar3gla/An-Embedded-Weather-Quester.)

---

### Bluetooth Controlled Robot Car *(CECS 447)*
HC-05 Bluetooth over UART1 · L298N motor driver · hardware PWM · two operating modes.

[View Repository](https://github.com/ar3gla/A-BlueTooth-Controlled-Robot-Car)

---

### I2C Communication System *(CECS 447)*
MPU6050 IMU · TCS34725 color sensor · I2C LCD backpack · servo control · UART debugging.

[View Repository](https://github.com/ar3gla/I2C-Comminucation-)

---

### Digital Piano & Music Box *(CECS 447)*
SysTick interrupts · 6-bit R-2R DAC · square wave & sine wave audio · 4 songs · 3 octaves.

[View Repository](https://github.com/ar3gla/Digital-Piano)

---

## Honors

- **SROP Fellowship** · Summer Research Opportunities Program · University of Iowa · 2026
- **UROP Scholar** · Undergraduate Research Opportunity Program · CSULB
- **President's List / Dean's List** · CSULB · Spring 2023 · Spring 2025 · Fall 2025 · Spring 2026

---

## Education

**B.S. Computer Engineering** · California State University, Long Beach  
Major GPA: 3.571 · Cumulative GPA: 3.215 · Expected Fall 2026

*Relevant Coursework:* Embedded Systems I–III · Computer Logic Design I & II · Computer Architecture · Digital Signal Processing · Algorithms · Programming & Data Structures in C++

---

[LinkedIn](https://linkedin.com/in/aregla) · [GitHub](https://github.com/ar3gla)

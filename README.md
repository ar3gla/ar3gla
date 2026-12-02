# Alfredo Regla

**Computer Engineering | CSULB**  
Embedded Systems · IoT · Low-Level Firmware · ARM Cortex-M4

---

## About

Senior Computer Engineering student at California State University, Long Beach with hands-on experience in embedded systems, IoT development, and autonomous vehicle research. I enjoy working at the hardware-software boundary — writing low-level C firmware, designing circuits, and interfacing directly with microcontroller peripherals.

Outside of engineering, I love watching MMA and 70mm films.

---

## Skills

**Languages:** C · Embedded C · Python · Assembly (ARM)  
**MCUs:** TM4C123GXL (ARM Cortex-M4F) · TivaC  
**Protocols:** UART · I2C · SPI · 1-Wire (WS2812B)  
**Peripherals:** GPIO · PWM · SysTick · ADC · SSI  
**Tools:** Keil MDK · KiCad · TivaWare · Git  
**Hardware:** Breadboard prototyping · PCB design · Circuit simulation (LTspice) · 3D printing  

---

## Projects

### Othello+ — Reversi-ously Smart *(Senior Capstone, CECS 490A/B)*
> An electronically enhanced physical Othello board with embedded AI

Built a fully standalone Othello board using an 8×8 infrared sensor matrix, 64 WS2812B addressable RGB LEDs, an ST7735R LCD display, and a Minimax AI opponent (depth-6, alpha-beta pruning) running entirely on a TM4C123GXL at 80 MHz. Designed the KiCad schematics, hand-soldered the full 64-sensor PCB, and developed a custom 3D-printed internal support structure.

- Automatic piece detection · Rule enforcement · Score tracking
- Human vs. Human and Human vs. AI modes
- AI response time: ~1–2 seconds at depth-6

[View Repository](https://github.com/ar3gla/Othello---Capstone-Project)

---

### WeatherQuest — Embedded IoT Weather Station *(CECS 447)*
> WiFi weather station displaying live data on a color LCD

CC3100 WiFi BoosterPack + TM4C123 fetching live weather from openweathermap.org over HTTP and displaying temperature and conditions on an ST7735R SPI LCD.

[View Repository](https://github.com/ar3gla/An-Embedded-Weather-Quester.)

---

### Bluetooth Controlled Robot Car *(CECS 447)*
> HC-05 Bluetooth + UART1 + L298N motor driver + PWM

Two-mode robot car (demo patterns and free-drive) controlled wirelessly from a smartphone terminal.

[View Repository](https://github.com/ar3gla/A-BlueTooth-Controlled-Robot-Car)

---

### UART Serial Communication *(CECS 447)*
> Two-MCU UART system with interrupt-driven I/O and PWM modes

Dual TM4C123 boards communicating over UART0, UART4, and UART5 with three operating modes.

[View Repository](https://github.com/ar3gla/UART-Communcation)

---

### I2C Communication System *(CECS 447)*
> MPU6050 IMU · TCS34725 color sensor · I2C LCD backpack

Multi-module I2C system with servo control, sensor fusion, and UART debugging.

[View Repository](https://github.com/ar3gla/I2C-Comminucation-)

---

### Digital Piano & Music Box *(CECS 447)*
> SysTick interrupts · R-2R DAC · square wave & sine wave audio

Two-system digital piano on TM4C123 — Part 1 uses GPIO square wave via SysTick, Part 2 uses a 6-bit R-2R ladder DAC with a 64-sample sine lookup table. Four songs, three octaves, auto-play mode.

[View Repository](https://github.com/ar3gla/Digital-Piano)

---

## Education

**B.S. Computer Engineering**  
California State University, Long Beach  
Expected Graduation: 2026

---

## Contact

[LinkedIn](https://linkedin.com/in/alfredo-regla) · [GitHub](https://github.com/ar3gla)

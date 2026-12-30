# Corey Ahl's Engineering Notebook

> Electrical and Computer Engineering Major | Virginia Tech | Graduating 2028
> Projects I've worked on while at Virginia Tech

## Contact & Links

- **Email:** corahl@vt.edu
- **Phone / Location / Citizenship:** 703-357-7809 | Fredericksburg, VA 22407 | United States Citizen
- **LinkedIn:** https://www.linkedin.com/in/corey-ahl-0b1390280
- **GitHub:** https://github.com/ahlcorey
- **Interactive Web Portfolio:** https://ahlcorey.github.io/
- **Resume (PDF):** https://ahlcorey.github.io/resume.pdf

## Project Index

| # | Project | Semester | Dates | Summary |
| :--- | :--- | :--- | :--- | :--- |
| 01 | 8-bit Multi-Cycle ALU ASIC | Fall 2026 | September to December 2026 | 8-bit Multi-Cycle ALU with NOT, NAND, NOR, XOR, NEG, ADD, SUBab, SUBba, CSL, CSR, LSL, ASR, and MUL instructions |
| 02 | 3-lead EKG system | Fall 2026 | September to December 2026 | 4-Stage (IA, Bandpass, Lowpass, Notch) 3-Lead EKG System (two differential and one grounding). |
| 03 | Home audio system | Spring 2026 | January to May 2026 | Three band equalizer leading into a Class-D amplifier |
| 04 | Embedded Minesweeper | Spring 2026 | April 2026 | I wrote the C firmware for a joystick-controlled game of Minesweeper on a TI MSP432. |
| 05 | 16-bit single-cycle processor | Fall 2025 | August to December 2025 | I designed a 16-bit processor that completes each instruction in one clock cycle. |
| 06 | Wearable step tracker | Spring 2024 | January to May 2024 | Our team of four built a leg-mounted tracker that sends motion data to a computer. |

## Engineering Projects

### Fall 2026

#### 01. 8-bit Multi-Cycle ALU ASIC

- **Dates:** September to December 2026
- **Summary:** 8-bit Multi-Cycle ALU with NOT, NAND, NOR, XOR, NEG, ADD, SUBab, SUBba, CSL, CSR, LSL, ASR, and MUL instructions
- **Technical Highlights:**
  - Operands A, B, and the opcode come from a single bus over multiple cycles
  - Has a core and controller ALU for managing register saving and deciding outputs
  - Multiplication takes several clock cycles, using a shift-and-add approach.
- **Notes for the Future:** For this I wanted to use a couple of custom cells I made rather than just the standard, but since I had made the pin locations incorrect relative to the standard Sky130_9T sizing I was unable to. If I was to go back I would redo my cell layout such that those could also be used.
- **Visual Figures (available on web portfolio):** 5 figures (ASIC Layout, Valid DRC, Logical and Arithmetic Verification, Multiply Operation Verification, Verilog Model Architecture)

#### 02. 3-lead EKG system

- **Dates:** September to December 2026
- **Summary:** 4-Stage (IA, Bandpass, Lowpass, Notch) 3-Lead EKG System (two differential and one grounding).
- **Architecture / Stages:** Instrument Amplifier (66 dB differential gain) -> Bandpass (0.5 to 723 Hz) -> Low-pass (40 Hz) -> Notch (60 Hz)
- **Technical Highlights:**
  - The IA had a common mode attenuation of 50 dB.
  - Each stage was tested by an oscilloscope, as well as the overall system.
- **Notes for the Future:** Here I want it to work based on battery, and to not need to be hooked up to oscilloscope. Currently working on another iteration of this that will be battery powered PCB that connects to an ESP32 S3 and a small screen.
- **Visual Figures (available on web portfolio):** 2 figures (Scope Data for Heartbeat, Breadboard Design)

### Spring 2026

#### 03. Home audio system

- **Dates:** January to May 2026
- **Summary:** Three band equalizer leading into a Class-D amplifier
- **Architecture / Stages:** Equalizer (Bass, mids and treble) -> Modulation (100 kHz PWM) -> Switching (200 ns dead time)
- **Technical Highlights:**
  - The equalizer kept ripple below 4 dB.
  - I added a delay between switches to prevent both from turning on at once.
  - I checked the design in LTspice and on the bench with an Analog Discovery 2.
- **Notes for the Future:** The equalizer section here was extremely finicky, mostly due to being densely packed on a breadboard. If I come back to this in the future, I would simplify design and either separate across multiple boards or put on PCB.
- **Visual Figures (available on web portfolio):** 4 figures (Breadboarded circuit, Switching output stage results, Modulating output stage results, Triangle wave generator results)

#### 04. Embedded Minesweeper

- **Dates:** April 2026
- **Summary:** I wrote the C firmware for a joystick-controlled game of Minesweeper on a TI MSP432.
- **Technical Highlights:**
  - I wrote a hardware abstraction layer to separate the game logic from the board.
  - I read the joystick through the ADC and the buttons through GPIO registers.
  - The UART connection can switch baud rates during play.
- **Visual Figures (available on web portfolio):** 2 figures (Minesweeper running on the board, System Diagram)

### Fall 2025

#### 05. 16-bit single-cycle processor

- **Dates:** August to December 2025
- **Summary:** I designed a 16-bit processor that completes each instruction in one clock cycle.
- **Technical Highlights:**
  - The instruction set supports arithmetic, logic and memory operations.
  - I traced signals in the Quartus simulator to find and fix logic errors.
- **Visual Figures (available on web portfolio):** 1 figure

### Spring 2024

#### 06. Wearable step tracker

- **Dates:** January to May 2024
- **Summary:** Our team of four built a leg-mounted tracker that sends motion data to a computer.
- **Architecture / Stages:** Sensor (MEMS accelerometer) -> Arduino (Readings over I²C) -> Bluetooth (Wireless transfer) -> Python (Desktop analysis)
- **Technical Highlights:**
  - I programmed the Arduino to read the sensor and send its data over Bluetooth.
  - I wrote the Python script that interprets the readings.
  - I assembled the battery-powered circuit with 5 V to 3.3 V conversion.
- **Visual Figures (available on web portfolio):** 3 figures (Physical Assembly, Data Output, CAD Model)

## Resume

### Education

- **B.S. in Electrical and Computer Engineering | Virginia Tech** — Blacksburg, VA | Expected Graduation: May 2028 | GPA: 3.72/4.0
- **Relevant Classes:** Analog Electronics, Intro to Power Systems, AC Circuit Design, Circuits and Devices, Signals and Systems, Embedded Systems, Digital Design 1, VLSI Design, Computer Architecture
- **Awards and Honors:** President’s List – Fall 24, Dean’s List – Spring 25/26, Fall 25/26

### Skills

- **Electrical/Hardware:** Soldering, Oscilloscope, Multimeter, Arduino
- **Programs:** Cadence, Quartus/Questa, LTspice, KiCad, AutoCAD (certified), Microsoft Suite, GitHub, ANSYS HFSS
- **Programming:** Verilog, C/C++, Python, MATLAB

### Experience

#### Tutor | Virginia Tech
*August 2026 – December 2026*

- Worked as a tutor for Data Structures and Computer Architecture classes for 6 hours per week

#### Data Science Intern | Permiso Security
*April 2025 – November 2025*

- Coded open-source CLI python tool for cleaning data, downloaded by over 100 people on GitHub
- Built data processing pipeline to create ~30,000 user profiles in ADX for anomaly classification
- Communicated system design progress to team leadership weekly
- Developed ADX KQL data monitoring dashboards with field normalization

### Resume Project Highlights

> Concise resume bullet points complementing the full Engineering Projects documentation above.

#### 3-Lead EKG System
*September 2026 – December 2026*

- Designed and tested Instrumentation Amplifier giving 66 dB differential mode gain and -50 dB common mode attenuation
- Designed and tested 0.5 - 723 Hz bandpass, 40 Hz lowpass and 60 Hz notch filtering stages using oscilloscope

#### 8-Bit Multi-Cycle ALU ASIC
*September 2026 – December 2026*

- Coded Verilog model in Quartus, with single bus input, containing logical and arithmetic instructions and a multi-cycle multiply instruction
- Turned Verilog model into ASIC model using Cadence Innovus, and verified timing

#### Home Audio System
*January 2026 – May 2026*

- Designed and built a 3-band graphic equalizer (Bass, Mid-range, Treble) with a <4 dB ripple
- Created modulating stage of Class-D amplifier, using Arduino to generate 100 kHz PWM wave
- Built switching stage of Class-D amplifier, with deadtime circuit to generate 200 ns of delay
- Validated using LTspice simulations and AD2 to ensure the design met project requirements

#### Embedded Minesweeper | Academic
*April 2026*

- Developed C firmware for TI MSP432 microcontroller, implementing a custom HAL and FSM to drive complex game logic
- Interfaced with multiple peripherals, including LCD screen via SPI, Joystick via ADC, and buttons through GPIO memory-mapped registers
- Implemented UART communication for sending info to the game, with changeable baud rate

---

*For interactive figures, diagrams, and PDF downloads (Resume PDF and Portfolio PDF), visit [https://ahlcorey.github.io/](https://ahlcorey.github.io/).*

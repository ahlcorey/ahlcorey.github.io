# Corey Ahl's Engineering Notebook

> Electrical and Computer Engineering Major | Virginia Tech | Graduating 2028
> Projects I've worked on while at Virginia Tech

## Contact & Links

- **Email:** corahl@vt.edu
- **LinkedIn:** https://www.linkedin.com/in/corey-ahl-0b1390280
- **GitHub:** https://github.com/ahlcorey
- **Interactive Web Portfolio:** https://ahlcorey.github.io/
- **Resume (PDF):** https://ahlcorey.github.io/resume.pdf

## Project Index

| # | Project | Semester | Dates | Summary |
| :--- | :--- | :--- | :--- | :--- |
| 01 | 8-bit Multi-Cycle ALU ASIC | Fall 2026 | September to December 2026 | 8-bit Multi-Cycle ALU with NOT, NAND, NOR, XOR, NEG, ADD, SUBab, SUBba, CSL, CSR, LSL, ASR, and MUL instructions |
| 02 | 3-lead EKG System | Fall 2026 | September to December 2026 | 4-Stage (IA, Bandpass, Lowpass, Notch) 3-Lead EKG System (two differential and one grounding). |
| 03 | Home Audio System | Spring 2026 | January to May 2026 | Three band equalizer leading into a Class-D amplifier |
| 04 | Embedded Minesweeper | Spring 2026 | April 2026 | I wrote the C firmware for a game of Minesweeper on a TI MSP432. |
| 05 | 16-bit Single-Cycle Processor | Fall 2025 | August to December 2025 | Designed 16-bit single-cycle processor, with no control instruction capability. |
| 06 | Wearable Step Tracker | Spring 2025 | January to May 2025 | Our team of four built a leg-mounted tracker that sends motion data to a computer. |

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

#### 02. 3-lead EKG System

- **Dates:** September to December 2026
- **Summary:** 4-Stage (IA, Bandpass, Lowpass, Notch) 3-Lead EKG System (two differential and one grounding).
- **Architecture / Stages:** Instrument Amplifier (66 dB differential gain) -> Bandpass (0.5 to 723 Hz) -> Low-pass (40 Hz) -> Notch (60 Hz)
- **Technical Highlights:**
  - The IA had a common mode attenuation of 50 dB.
  - Each stage was tested by an oscilloscope, as well as the overall system.
- **Notes for the Future:** Here I want it to work based on battery, and to not need to be hooked up to oscilloscope. Currently working on another iteration of this that will be battery powered PCB that connects to an ESP32 S3 and a small screen.
- **Visual Figures (available on web portfolio):** 2 figures (Scope Data for Heartbeat, Breadboard Design)

### Spring 2026

#### 03. Home Audio System

- **Dates:** January to May 2026
- **Summary:** Three band equalizer leading into a Class-D amplifier
- **Architecture / Stages:** Equalizer (Bass, mids and treble) -> Modulation (100 kHz PWM) -> Switching (200 ns dead time)
- **Technical Highlights:**
  - The equalizer kept ripple below 4 dB.
  - Added delay using RC diode method to add dead-time to switching stage.
  - Validated the design in simulation with LTspice and physically with oscilloscope (Analog Discovery 2).
- **Notes for the Future:** The equalizer section here was extremely finicky, mostly due to being densely packed on a breadboard. If I come back to this in the future, I would simplify design and either separate across multiple boards or put on PCB.
- **Visual Figures (available on web portfolio):** 4 figures (Breadboarded circuit, Switching output stage results, Modulating output stage results, Triangle wave generator results)

#### 04. Embedded Minesweeper

- **Dates:** April 2026
- **Summary:** I wrote the C firmware for a game of Minesweeper on a TI MSP432.
- **Technical Highlights:**
  - Wrote custom HAL for controlling screen and reading button inputs.
  - The UART connection can switch baud rates during play.
  - Used VIC to make code non-blocking.
- **Notes for the Future:** In the future would've added the joystick as a control option as well, currently just takes UART input to select squares.
- **Visual Figures (available on web portfolio):** 2 figures (Minesweeper running on the board, System Diagram)

### Fall 2025

#### 05. 16-bit Single-Cycle Processor

- **Dates:** August to December 2025
- **Summary:** Designed 16-bit single-cycle processor, with no control instruction capability.
- **Technical Highlights:**
  - The instruction set supports arithmetic, logic and memory operations.
  - Validated using Quartus waveforms to ensure correct operation.
- **Visual Figures (available on web portfolio):** 1 figure (Quartus Simulation Annotated)

### Spring 2025

#### 06. Wearable Step Tracker

- **Dates:** January to May 2025
- **Summary:** Our team of four built a leg-mounted tracker that sends motion data to a computer.
- **Architecture / Stages:** Sensor (MEMS accelerometer) -> Arduino (Readings over I²C) -> Bluetooth (Wireless transfer) -> Python (Desktop analysis)
- **Technical Highlights:**
  - Programmed the Arduino to read the sensor and send its data over Bluetooth.
  - Wrote the Python script that interprets the readings.
- **Visual Figures (available on web portfolio):** 3 figures (Physical Assembly, Data Output, CAD Model)

---

*For interactive figures, diagrams, and PDF downloads (Resume PDF and Portfolio PDF), visit [https://ahlcorey.github.io/](https://ahlcorey.github.io/).*

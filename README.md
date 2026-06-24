# 🚀 Embedded-C STM32 Arsenal

Welcome to the **Embedded-C STM32 Arsenal**.

This repository serves as the hardware foundation of my broader **AI Systems Engineer Roadmap**. Before building intelligent systems, edge AI applications, and distributed IoT architectures, it is essential to understand how software interacts directly with hardware.

The goal of this repository is to develop a strong understanding of:

* Embedded C Programming
* ARM Cortex-M Architecture
* STM32 Microcontrollers
* Memory-Mapped I/O
* Interrupt-Driven Systems
* Peripheral Programming
* Real-Time Embedded Concepts

This repository documents my progression through **Miro Samek's Embedded Systems Course**, STM32 datasheets, reference manuals, and hands-on experimentation using the STM32F103 "BluePill" development board.

---

# 🎯 Why This Repository Exists

Modern AI systems do not live only in cloud servers.

Many intelligent systems operate at the edge:

* Smart Sensors
* IoT Devices
* Robotics Platforms
* Autonomous Systems
* TinyML Applications
* Industrial Controllers

To understand these systems deeply, I am building knowledge from the lowest layers upward:

```text
Embedded C
    ↓
STM32 & ARM Cortex-M
    ↓
Real-Time Systems
    ↓
IoT Systems
    ↓
Edge AI
    ↓
AI Systems Engineering
```

---

# 🧠 Engineering Philosophy

This repository prioritizes:

* Understanding over code generation
* Register-level programming before abstraction layers
* Datasheet-driven development
* Incremental experimentation
* Documentation of debugging processes
* Building systems from first principles

The objective is not only to make STM32 projects work, but to understand **why they work**.

---

# 🛠️ Hardware Ecosystem

| Component                     | Description                                        |
| ----------------------------- | -------------------------------------------------- |
| STM32F103C8T6 (BluePill)      | ARM Cortex-M3 microcontroller running up to 72 MHz |
| ST-Link V2                    | Programming and debugging interface using SWD      |
| USB-to-TTL Converter          | UART communication with PC terminal                |
| Breadboard & Basic Components | LEDs, buttons, resistors, sensors, and peripherals |

---

# 💻 Software Stack & Toolchain

This repository uses a lightweight and professional STM32 workflow.

### STM32CubeMX

Used for:

* Clock configuration
* Peripheral configuration
* Pin mapping
* Initial project generation

### STM32CubeIDE

Used for:

* Embedded C development
* Compilation
* Debugging
* Build management

### STM32CubeProgrammer

Used for:

* Flashing firmware
* Device verification
* Memory inspection

### GCC ARM Toolchain

Used as the underlying compiler toolchain for Cortex-M development.

---

# 🗺️ Learning Roadmap

## 🟥 Phase 1 — Bare-Metal Fundamentals

* [ ] Build Process (Compile, Link, Startup Files)
* [ ] Understanding Memory Layout
* [ ] Pointer Mastery
* [ ] Memory-Mapped I/O
* [ ] Volatile Keyword
* [ ] Bitwise Operations
* [ ] Register Manipulation
* [ ] Reading Datasheets & Reference Manuals

---

## 🟩 Phase 2 — Core Peripheral Programming

* [ ] GPIO
* [ ] LED Control
* [ ] Button Input
* [ ] RCC (Clock Configuration)
* [ ] Interrupts
* [ ] NVIC
* [ ] Timers
* [ ] PWM Generation

---

## 🟪 Phase 3 — Communication Protocols

* [ ] UART / USART
* [ ] I2C
* [ ] SPI
* [ ] Peripheral Integration
* [ ] Sensor Communication

---

## 🟦 Phase 4 — Data Acquisition & Edge AI Foundations

* [ ] ADC
* [ ] DMA
* [ ] Sensor Data Collection
* [ ] Data Buffering
* [ ] Embedded Signal Processing Basics
* [ ] Edge AI Preparation

---

# 📊 Progress Tracker

| Module             | Status |
| ------------------ | ------ |
| Build Process      | ⬜      |
| Pointer Mastery    | ⬜      |
| Memory-Mapped I/O  | ⬜      |
| Volatile Keyword   | ⬜      |
| Bitwise Operations | ⬜      |
| GPIO               | ⬜      |
| Interrupts         | ⬜      |
| RCC                | ⬜      |
| Timers             | ⬜      |
| PWM                | ⬜      |
| UART               | ⬜      |
| I2C                | ⬜      |
| SPI                | ⬜      |
| ADC                | ⬜      |
| DMA                | ⬜      |

---

# 🔗 Connections to Core Computer Science

Many STM32 concepts directly reinforce fundamental Computer Science subjects.

| Embedded Concept     | CS Connection                        |
| -------------------- | ------------------------------------ |
| Memory-Mapped I/O    | Computer Organization & Architecture |
| Register Programming | Assembly & Instruction Sets          |
| Interrupt Handling   | Operating Systems                    |
| DMA                  | Computer Architecture                |
| UART / SPI / I2C     | Computer Networks & Communication    |
| Timers               | Real-Time Systems                    |
| Memory Layout        | Systems Programming                  |

This repository serves as a practical bridge between hardware and theoretical computer science.

---

# 📂 Repository Structure

```text
Embedded-C-STM32-Arsenal/

├── 01_Blinky_Test/
├── 02_Register_Access/
├── 03_GPIO/
├── 04_RCC/
├── 05_Interrupts/
├── 06_Timers_PWM/
├── 07_UART/
├── 08_I2C/
├── 09_SPI/
├── 10_ADC_DMA/

├── Core/
│   ├── Src/
│   └── Inc/

├── Documentation/
│   ├── Notes/
│   ├── Datasheets/
│   ├── Debugging/
│   ├── Diagrams/
│   └── DailyLogs/

└── README.md
```

---

# 📚 Learning Resources

* Miro Samek Embedded Systems Course
* STM32F103 Reference Manual
* STM32F103 Datasheet
* ARM Cortex-M3 Documentation
* STMicroelectronics Official Documentation

---

# 🎯 Long-Term Goal

This repository is one component of a larger engineering journey:

```text
Mathematics
    ↓
C/C++
    ↓
Data Structures & Algorithms
    ↓
Computer Organization
    ↓
Operating Systems
    ↓
Computer Networks
    ↓
Embedded C
    ↓
STM32
    ↓
IoT Systems
    ↓
Edge AI
    ↓
AI Systems Engineering
```

Each project, experiment, and note added here contributes toward building a strong foundation in systems engineering and hardware-aware computing.

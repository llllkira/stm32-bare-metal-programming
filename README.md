# STM32 Bare-Metal Programming

A collection of STM32F407VG projects developed using **bare-metal C programming and direct register manipulation**, without relying on the STM32 HAL for peripheral configuration.

The objective of this repository is to develop a deeper understanding of the STM32 architecture, peripheral registers, GPIO configuration, polling, interrupts, and timer-based operations.

## Hardware Platform

- **Microcontroller:** STM32F407VGT6
- **Development Board:** STM32F4 Discovery
- **Programming Language:** C
- **Development Environment:** STM32CubeIDE
- **Reference Manual:** RM0090 – STM32F405/415, STM32F407/417, STM32F427/437 and STM32F429/439 advanced Arm-based 32-bit MCUs
- **Programming Approach:** Direct register manipulation (Bare-metal C)

## Projects

### 1. Bare-Metal LED Blinking

**Directory:** `baremetal_blink/`

Implementation of LED blinking using direct register manipulation.

**What was implemented:**
- Enabling the GPIOD peripheral clock through the RCC register.
- Configuring PD12 as a GPIO output.
- Controlling the LED through the GPIO port registers.
- Implementing a software delay using a decrementing while loop.

**Concepts explored:**
- STM32 memory-mapped peripheral registers.
- RCC peripheral clock enabling.
- GPIO mode configuration.
- Direct register manipulation.
- Software delays.

### 2. GPIO Button Input – Polling

**Directory:** `baremetal_btn_poll/`

Implementation of button-controlled LED operations using GPIO polling.

Two approaches were explored:

**A. Press-and-hold operation**

The LED remains ON while the button is pressed and turns OFF when released.

A software delay was introduced for basic switch debouncing.

**B. Toggle operation**

The LED changes its state each time a new button press is detected.

The implementation uses:
- GPIO input polling.
- Previous and current button-state tracking.
- Rising-edge detection through software.
- A software delay for basic debouncing.

The press-and-hold implementation is retained in the source code as a commented-out section.

**Concepts explored:**
- GPIO input configuration.
- Reading input states through GPIO IDR.
- Button polling.
- Software edge detection.
- State tracking.
- Basic switch debouncing.

### 3. External Interrupt – EXTI

**Directory:** `baremetal_btn_exti/`

Implementation of button-controlled LED toggling using external interrupts instead of continuously polling the button state.

When a button event is detected, the corresponding interrupt handler executes and toggles the LED.

**Concepts explored:**
- External interrupt configuration.
- EXTI peripheral.
- NVIC interrupt configuration.
- Interrupt-driven GPIO operations.
- Interrupt service routines (ISR).

**Current limitation:**

Switch debouncing has not yet been implemented. Consequently, mechanical button bouncing can generate multiple interrupt events from a single physical press.

This project establishes the foundation for implementing interrupt-based debouncing using an STM32 timer.

## GPIO Connections

| Component | STM32 Pin |
|---|---|
| Onboard LED | PD12 |
| User Button | PA0 |

## Documentation and Demonstrations

Screenshots and demonstration videos will be added to the respective project directories to illustrate the implementations and their behaviour.

## Future Development

The next planned improvements include:

- Implementing button debouncing using a basic timer.
- Exploring timer configuration through direct register manipulation.
- Improving input handling and interrupt reliability.
- Exploring additional STM32 peripherals without relying on HAL.

## Learning Objectives

This repository documents my progression in STM32 bare-metal programming, with emphasis on understanding the hardware rather than depending entirely on high-level abstraction libraries.

All peripheral configurations are developed with reference to the STM32F4 reference manual (RM0090).

---

**Author:** llllkira

**Platform:** STM32F407 Discovery

# STM32 Embedded Fishing Game Console

**Designed and implemented a real-time, interrupt-driven portable gaming console on an STM32F7 microcontroller, featuring a custom-built graphics engine and hardware-accelerated physics.**

## Project Overview

This project is a bare-metal embedded game built on the **STM32F767ZI** microcontroller. It demonstrates advanced usage of the ARM Cortex-M7 peripherals to create a fluid, responsive gaming experience without the overhead of an operating system.

## Key Features

### 🎮 Game Engine & Physics

- **Frame-rate Independent Physics:** Implements a delta-time (`dt`) integration loop, ensuring consistent game speed and physics calculations (fish movement, tension decay) regardless of CPU load.
- **Finite State Machine (FSM):** manages complex application logic, transitioning cleanly between Play, Shop, and Game Over states.
- **Hardware Randomness:** Utilizes the STM32 **RNG peripheral** for true hardware-based random generation of fish spawns and enemy behavior.

### 🎨 Graphics & Optimization

- **"Dirty Rectangle" Rendering:** A custom rendering algorithm that optimizes SPI bus usage by only updating pixels that have changed position. This allows for high frame rates on the ILI9341 display without the need for full-screen clearing or double buffering.
- **Custom Sprite System:** Efficient sprite management for game entities (boats, fish, hooks).

### ⚡ Hardware Integration

- **Interrupt-Driven Input:**
  - **Rotary Encoder:** Uses EXTI interrupts for the fishing reel mechanic, ensuring no missed pulses.
  - **Joystick:** Uses **ADC with DMA** for continuous, non-blocking input polling.
- **Haptic Feedback:** Integrates **PWM (Pulse Width Modulation)** on hardware timers to drive a vibration motor, syncing physical feedback with in-game tension events.

## Hardware Requirements

- **Microcontroller:** STM32F767ZI Nucleo (or similar STM32F7 board)
- **Display:** ILI9341 TFT LCD (SPI Interface)
- **Input:** Rotary Encoder, Joystick, Push Buttons
- **Output:** Vibration Motor (PWM driven)

## Built With

- **Language:** C
- **IDE:** STM32CubeIDE
- **Libraries:** STM32 HAL (Hardware Abstraction Layer)

## How to Build

1.  Open **STM32CubeIDE**.
2.  Select **File > Open Projects from File System...**
3.  Navigate to this directory and import the project.
4.  Build the project (Hammer icon).
5.  Run/Debug on your STM32 hardware.

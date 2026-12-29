# S31 PROTOT — Digital Audio Player

![Hardware](https://img.shields.io/badge/Hardware-Untested-orange)
![Firmware](https://img.shields.io/badge/Firmware-Not%20Developed-red)
![PCB](https://img.shields.io/badge/PCB-4%20Layer-green)
![KiCad](https://img.shields.io/badge/KiCad-10-blue)
![Fabrication](https://img.shields.io/badge/Fabrication-Files%20Ready-success)
![Revision](https://img.shields.io/badge/Revision-2-purple)

A compact, standalone digital audio player designed around the
ESP32-S31-WROOM-1, featuring an Adafruit PCM5122 DAC and an
OPA1622 headphone amplifier.

Designed by **SEACIDE Labs**.

> [!WARNING]
> **This project has not yet been fabricated or physically tested.**
> Manufacturing files are available, but hardware functionality
> remains unverified. No firmware is currently available.

![S31 PROTOT PCB Render](images/s31-pcb-render.png)

## About This Project

I started this project out of my interest in high-quality audio,
embedded systems, and PCB design. My goal was to create a compact
digital audio player capable of standalone Wi-Fi audio streaming
and local music playback.

The entire PCB was designed using KiCad, with particular attention
to audio circuitry, power distribution, signal integrity, and
compact component placement.

Unfortunately, the cost of PCB fabrication, components, and SMT
assembly is currently beyond my budget. Because of this, I haven't
been able to manufacture or test the board, and firmware development
has yet to begin.

I decided to share the project with the community instead of
letting it sit on my computer.

If you're interested in building it, improving the design, or
developing firmware, I'd love to see what you create.

## Hardware Specifications

| Feature | Specification |
| --- | --- |
| Microcontroller | ESP32-S31-WROOM-1 |
| DAC | Adafruit PCM5122 #6421 |
| Headphone amplifier | Texas Instruments OPA1622 |
| Audio interface | I²S |
| Volume control | I²C digital volume control |
| Storage | microSD |
| USB | Dual USB-C |
| Programming | USB-to-UART |
| Native USB | USB 2.0 High-Speed |
| Headphone output | 3.5 mm amplified output |
| Line output | 3.5 mm DAC output |
| Input power | Regulated 5 V / 2 A supply |
| External controls | Optional three-button module |
| PCB dimensions | 70 × 40 mm |
| PCB thickness | 1.6 mm |
| Copper layers | 4 |
| Assembly | Single-sided SMT |
| PCB stackup | JLC04161H-3313 |
| Design software | KiCad 10 |

## PCB Gallery

### 3D Assembly

![3D Assembly](images/s31-3d-assembly.webp)

### PCB Layout and Routing

![PCB Layout](images/s31-pcb-layout.webp)

### PCB Bottom View

<img src="images/s31-pcb-bottom.webp" width="450" alt="PCB underside">

*All images are digital renders or KiCad screenshots. No physical
prototype has been manufactured yet.*

## System Architecture

```mermaid
flowchart TD
    A[ESP32-S31] -->|I²S Audio| B[PCM5122 DAC]
    A -->|I²C Volume Control| B
    B --> C[OPA1622 Amplifier]
    C --> D[Headphone Output]
    B --> E[Line Output]
    F[microSD Card] --> A
    G[Wi-Fi Audio] -.-> A
    H[External Buttons] --> A
    I[USB-C] --> A
    J[5V Power Input] --> K[Power Management]
    K --> A
    K --> B
    K --> C

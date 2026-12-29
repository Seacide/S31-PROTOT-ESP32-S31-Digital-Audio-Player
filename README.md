# S31 PROTOT — Digital Audio Player

![Hardware](https://img.shields.io/badge/Hardware-Untested-orange)
![Firmware](https://img.shields.io/badge/Firmware-Not%20started-red)
![PCB](https://img.shields.io/badge/PCB-4%20layers-green)
![KiCad](https://img.shields.io/badge/KiCad-10-blue)
![Fabrication](https://img.shields.io/badge/Fabrication-Files%20prepared-success)
![Revision](https://img.shields.io/badge/Revision-2-purple)

I designed S31 PROTOT to play music from a microSD card or over Wi-Fi without a computer. The 70 × 40 mm carrier pairs an ESP32-S31-WROOM-1 with a socketed Adafruit PCM5122 DAC and an OPA1622 headphone amplifier.

> [!WARNING]
> **I haven’t fabricated or tested this board yet. Firmware development hasn’t started.**
> The manufacturing files are available for review. The playback features below are plans for the prototype.

![KiCad render of the S31 PROTOT carrier with the DAC mounted above it](images/s31-pcb-render.png)

## Why I’m sharing this project

I wanted to learn how to fit a Wi-Fi audio player, a DAC and a headphone amplifier onto a small board. One design choice was to give the player two separate outputs. The Adafruit breakout provides line out, and the amplifier on the main board drives the headphone jack.

Fabrication, parts and assembly are beyond my budget right now. I’m sharing the KiCad files so others can review the design, experiment with it or help develop the firmware. If you build a board, I’d love to see a photo and hear what worked and what you had to change.

## Hardware specifications

| Feature | Design |
| --- | --- |
| Microcontroller | ESP32-S31-WROOM-1 |
| DAC | Socketed Adafruit PCM5122 breakout #6421 |
| Headphone amplifier | Texas Instruments OPA1622 |
| Audio and control | I²S audio and I²C digital volume control |
| Storage | microSD socket |
| USB-C | J1 USB-to-UART and J2 native USB 2.0 High-Speed |
| Audio outputs | 3.5 mm line out on the DAC and 3.5 mm headphone out at J4 |
| Power | Regulated 5 V supply rated for 2 A |
| Optional controls | External three-button module on a four-wire JST SUR harness |
| PCB | 70 × 40 mm, 1.6 mm nominal thickness, top-side SMT |
| Stackup | JLC04161H-3313, signal and power on the outer layers, two inner ground planes |
| Design software | KiCad 10 |

## PCB gallery

These images show the design in KiCad. Click a view to inspect it at full size.

| 3D assembly | PCB routing | Underside |
| --- | --- | --- |
| [![Angled view of the stacked DAC](images/s31-3d-assembly.webp)](images/s31-3d-assembly.webp) | [![Routing in KiCad](images/s31-pcb-layout.webp)](images/s31-pcb-layout.webp) | [![Bottom copper and through-holes](images/s31-pcb-bottom.webp)](images/s31-pcb-bottom.webp) |

## System architecture

The dashed arrow shows the planned Wi-Fi streaming feature.

```mermaid
flowchart TD
    SD[microSD card] --> MCU[ESP32-S31]
    WiFi[Wi-Fi audio] -.-> MCU
    Keys[External buttons] --> MCU
    USB[USB-C ports] <--> MCU
    MCU -->|I²S audio| DAC[PCM5122 DAC]
    MCU -->|I²C volume control| DAC
    DAC --> Line[Line output]
    DAC --> Amp[OPA1622 amplifier]
    Amp --> HP[Headphone output]
    Power[5 V input] --> Rails[Power management]
    Rails --> MCU
    Rails --> DAC
    Rails --> Amp
```

## Project files

| File | Contents |
| --- | --- |
| [KiCad 10 project](KiCad/S31%20PROTOT.kicad_pro) | Open this file to start editing |
| [Design sources](KiCad/) | Schematics, board layout, local libraries and 3D models |
| [Gerbers and drills](Manufacturing/S31_PROTOT_4L_RemoteButtons_JLCPCB_Gerbers.zip) | Four-layer PCB fabrication archive |
| [BOM](Manufacturing/BOM.csv) | Bill of materials |
| [CPL](Manufacturing/CPL_Top.csv) | Top-side component placement |
| [Assembly drawing](Manufacturing/Top_Assembly.pdf) | Component locations |
| [Board notes](Manufacturing/BOARD_NOTES.txt) | Stackup, wiring, DAC settings and prototype checks |
| [Verification reports](Manufacturing/Verification/) | KiCad checks and USB routing measurements |

## Board connections

| Reference | Connection |
| --- | --- |
| J4 | Amplified headphone output on the edge opposite the USB-C ports |
| J5 | Pin 1 is +5 V and pin 2 is ground |
| J6 | Pin 1 is ground. Pins 2, 3 and 4 connect to GPIO42, GPIO43 and GPIO44 respectively |
| U7 | PCM5122 breakout with 5 V power, 3.3 V I/O and I²C address `0x4C` |

For J6, the intended wiring uses normally open switches connected to ground and GPIO pull-ups enabled in firmware. Volume up, play/pause and volume down are suggested assignments.

## Prototype checks and next steps

The checked-in revision passed the configured KiCad electrical and design rule checks, with no schematic-to-PCB mismatches or unrouted connections. The 90 Ω USB differential impedance target and audio performance still need physical validation.

- [x] Complete schematics and four-layer routing
- [x] Generate fabrication and assembly files
- [ ] Fabricate and assemble the first prototype
- [ ] Check connector fit, power rails and operating temperatures
- [ ] Verify USB, Wi-Fi and microSD operation
- [ ] Measure headphone output, noise and distortion

## Firmware roadmap

I plan to start with a simple audio playback test before adding streaming and user controls.

- [ ] Set up ESP-IDF and initialize the PCM5122 over I²C
- [ ] Play a test tone over I²S and verify both audio channels
- [ ] Implement digital volume control and button handling
- [ ] Play WAV, FLAC and MP3 files from microSD
- [ ] Add Wi-Fi streaming and internet radio
- [ ] Explore browser controls and wireless firmware updates

## Contributing

Hardware reviews, firmware contributions and prototype test results are welcome. If you find a problem, please open a GitHub issue with the board revision, the relevant component or connection, and what you observed.

Please review the schematic, layout and component choices before ordering parts or boards. The first build may need corrections.

Designed by [Seacide](https://github.com/Seacide) · **SEACIDE Labs**

## License

Copyright (c) 2026 SEACIDE Labs.

The original hardware design is licensed under the CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P-2.0). See [LICENSE](LICENSE) for details.

Third-party components, libraries and 3D models remain subject to their respective licenses.

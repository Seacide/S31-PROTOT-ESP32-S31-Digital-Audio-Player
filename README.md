# S31 PROTOT

S31 PROTOT is a 70 × 40 mm four-layer audio-player carrier for the ESP32-S31-WROOM-1. It pairs a socketed Adafruit PCM5122 DAC breakout with an OPA1622 headphone amplifier. This repository documents the hardware prototype and its manufacturing files.

![KiCad render of the assembled S31 PROTOT carrier and stacked DAC](images/s31-pcb-render.png)

## Hardware

| Feature | Implementation |
| --- | --- |
| Audio | Adafruit PCM5122 #6421 with I²S audio and I²C volume control. The breakout provides line out, and J4 provides amplified headphone out. |
| USB | J1 is USB-to-UART. J2 connects to the native USB 2.0 High-Speed interface. |
| Storage | microSD socket connected to the ESP32-S31 SD interface. |
| Power | Regulated 5 V input at J5, pin 1 positive and pin 2 ground. Use a supply rated for 2 A. |
| Optional controls | J6 accepts a separate three-button PCB over a four-wire JST SUR harness. |
| PCB | 70 × 40 mm, nominally 1.6 mm thick, with top-side SMT and the JLC04161H-3313 stackup. |

## KiCad views

| 3D assembly | PCB routing | PCB underside |
| --- | --- | --- |
| <a href="images/s31-3d-assembly.webp"><img src="images/s31-3d-assembly.webp" width="245" alt="Angled view of the S31 carrier and stacked DAC"></a> | <a href="images/s31-pcb-layout.webp"><img src="images/s31-pcb-layout.webp" width="305" alt="S31 board routing in the KiCad PCB editor"></a> | <a href="images/s31-pcb-bottom.webp"><img src="images/s31-pcb-bottom.webp" width="123" alt="Underside of the S31 PCB showing through-holes and solder mask"></a> |

## Project files

- [KiCad project](KiCad/S31%20PROTOT.kicad_pro) with the main schematic, audio sheet, PCB and local libraries. Open the project in KiCad 10.
- [Gerbers and drills](Manufacturing/S31_PROTOT_4L_RemoteButtons_JLCPCB_Gerbers.zip) ready for the JLCPCB upload form.
- [BOM](Manufacturing/BOM.csv), [top-side placement file](Manufacturing/CPL_Top.csv), and [assembly drawing](Manufacturing/Top_Assembly.pdf).
- [Board notes](Manufacturing/BOARD_NOTES.txt) with the stackup, connector wiring, DAC firmware settings and prototype checks.
- [KiCad verification reports](Manufacturing/Verification) for the J4 and remote-button revision.

## Board connections

| Ref | Connection |
| --- | --- |
| J4 | Amplified headphone output. The socket opens on the edge opposite the USB-C ports. |
| J5 | Pin 1 is +5 V and pin 2 is ground. |
| J6 | Pin 1 is ground. Pins 2–4 connect to GPIO42, GPIO43 and GPIO44 respectively. Enable GPIO pull-ups for normally open switches wired to ground. |
| U7 | The socketed PCM5122 breakout takes 5 V power. It uses 3.3 V I/O and is strapped for I²C address `0x4C`. |

## Prototype status

The checked-in revision passed the configured KiCad ERC, DRC and schematic-to-PCB parity checks, with zero unrouted connections. The 90 Ω USB differential target and audio performance still require hardware validation. The render illustrates the assembled layout using component models. Firmware is outside the scope of this hardware repository.

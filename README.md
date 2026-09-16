# BEN_IC_CLOCK
Following Ben Eater  IC Clock

Please follow the project in his website https://eater.net
He is providing a great kit for the project, with a series of videos with his magistral explanation.



# IC Clock Module (PCB Version)

A Custom Printed Circuit Board (PCB) implementation of the IC clock module following the videos created  by **Ben Eater**. This repository contains the schematic diagrams, PCB layout files, and documentation required to build a permanent, reliable hardware clock instead of relying on standard breadboard wiring.

---

## Features

- **The Clock Modifications from Original**:
  - We added a 10v power to the power module to be able to handle large 7 segments displays with common anode.
  - Large 7 segment display common anode.
  - Selection using a switch for the frequency being use for the hour/minutes advance.
  - All modules are connecting using JST-XH connectors using 2.54 spacing
  - All board are same size and holes are positioned same place, so you can stack or include easy in any enclosure.


---

## Hardware & Components

This design transitions the original breadboard build layout onto a permanent PCB.

- 120 AC -> 12 V AC power adapter
- 


---

## Repository Structure


---

## Production & Assembly Instructions

1. **Manufacture the PCBs**: Download the zip directory inside the `hardware/gerbers/` folder. Upload it straight to any popular fabrication house (like JLCPCB, PCBWay, or OSH Park).
2. **Solder the Board**: Follow the component designations printed directly onto the board's silkscreen layer. Solder smaller passives (resistors, diodes) first, followed by IC sockets, and lastly buttons/potentiometers.
3. **Power Up & Test**: 
   - A
---

## Credits & References

- This hardware architecture is based entirely on the legendary tutorial series by [Ben Eater](https://eater.net/ "Ben Eater Home"). Check out his [YouTube explanation video]

---

##  License

This project is open-source hardware. Feel free to modify, manufacture, or redistribute it under the terms of the **MIT License**.




## Modifications:

2026-08-29
- I'm adding some large 7 segment displays requiring 10v. Need to change and modify the PowerSupply
- Created a PCB to interface individually with each display.
- Note his project is using a Cathode 7 segment display. I will have to make some changes for future
- May using some different chips around the logic.
- We are making modules and separating the project in multiple blocks in order to be able to reuse some.


Note: I'm new to KiCad and new to electronics , I'm using version 9.0 and using the project to learn new KiCad skills.


## BIG BEN_IC_CLOCK

I'm new to KiCad and new to electronics , I'm using version 9.0 and using the project to learn new KiCad skills.
I have been following Ben Eater for a while in his Youtube tutorials.

Please follow the project in his website https://eater.net
He is providing a great kit for the project, with a series of videos with his magistral explanation.

While I have been following his videos , I have been drawing the schematics in KiCad, at the moment he have not 
Provided any squematics officially. So take the current design with e a grain of salt and test before you commit 
To start building 

## Electronics learning

I have been using his project to learn KiCad and electronics, some of the key elements of the learning experience are:
- Building a simple linear power supply from 12 VAC transformer, using LM7805 and LM317
- Be able to use the 60HZ or 50HZ from the AC line to create a 1 HZ square signal.
- Use the LM339 to get a signal without noise using hysteresis.
- How to use RC network?
- How to use a resistor divider?
- How to use the counters?
- How to use the 7 segment display and the controller?
- How to use a bottom de-bouncer using a comparator?

## IC Clock (PCB Version)

A Custom Printed Circuit Board (PCB) implementation of the IC clock module following the videos created  by **Ben Eater**. This repository contains the schematic diagrams, PCB layout files, and documentation required to build a permanent, reliable hardware clock instead of relying on standard breadboard wiring.

---

## Features

- **The Clock Modifications from Original**:
  - We added a 10v power to the power module to be able to handle large 7 segments displays with common anode.
  - Large 7 segment display common anode.
  - Selection using a switch for the frequency being use for the hour/minutes advance.
  - All modules are connecting using JST-XH connectors using 2.54 spacing
  - All board are same size and holes are positioned same place, so you can stack or include easy in any enclosure.
  - I add also my own Fusion 360 case for the IC clock.
  - I'm using the CD4543 in order to have a solution for Anode bigger displays, but will also work cathode 7 segment.
  - I did feed the LM7805 from the 10v of the LM317, the LM7805 is working a little better and output cleaning.
  - I added PM/AM leds and also blinking LEDS for seconds driven by small transistors.


---

## Hardware & Components

This design transitions the original breadboard build layout onto a permanent PCB.

- 120 AC -> 12 V AC power adapter
- LM339
- LM7805
- LM317
- 74LS90, 74LS92, 74LS86, 74LS08, 74LS74, 74LS283,74LS85,CD4543


---

## Repository Structure
-- I was unable to find a way to have all the modules in one project in KiCad, but I found a way to keep them in the same structure.

The different folder are a KiCad Project, they share the same PCB format in a 50x100 MM, and mounting holes of 40x90.
Like Ben have been releasing each part like a month a part, I have been building each module individually. That provides a great reusability for each other projects. The size of the PCB also help with the pricing of the PCB.


The folder structure is:

- IC_CLOCK_1HZ_LEDS	
	Small PCB with the front leds that blink every second.
- IC_CLOCK_7SEG		
	The Displays are large and Common Anode, the PCB allow to attach the Display and add all resistors and controller.
- IC_CLOCK_AMPM_LEDS	
	Small PCB with the front leds for AM/PM 
- IC_CLOCK_CTL_339	
	Small PCB with the Bottoms for reset Seconds, and set minutes and hours.
- IC_CLOCK_LOGIC	
	All counters and logic for time	
- IC_CLOCK_POWER	
	Power for 5v and 10v (require by the large Displays) and the 60Hz square signal from the AC line.
- IC_CLOCK_TICK		
	Counters to set the seconds.	
- FUSION360		
	Folder with the Steps files from Fusion360 for the case.



## Production & Assembly Instructions

1. **Manufacture the PCBs**: Download the zip directory inside the `GRB` folder inside of each of the project. Upload it straight to any popular fabrication house (like JLCPCB, PCBWay, or OSH Park).
2. **Solder the Board**: Follow the component designations printed directly onto the board's silkscreen layer. Solder smaller passives (resistors, diodes) first, followed by IC sockets, and lastly buttons/potentiometers.
3. **Power Up & Test**: 


 -Note : 
   a)-Start with the Power Supply module: Validate is producing a 5V and 10V and the 60HZ 
   B)-Continue with the IC_CLOCK TICK , and validate if you have 
   
## Credits & References

- This hardware architecture is based entirely on the legendary tutorial series by [Ben Eater](https://eater.net/ "Ben Eater Home"). Check out his [YouTube explanation video]

---

##  License

This project is open-source hardware. Feel free to modify, manufacture, or redistribute it under the terms of the **MIT License**.



## Modifications:

* 2026-08-29
- I'm adding some large 7 segment displays requiring 10v. Need to change and modify the PowerSupply
- Created a PCB to interface individually with each display.
- Note his project is using a Cathode 7 segment display. I will have to make some changes for future
- May using some different chips around the logic.
- We are making modules and separating the project in multiple blocks in order to be able to reuse some.

* 2026-09-16
- Additional reorganization.
- Adding the Bottom control project IC_CLOCK_CTL_339

* 2026-09-20
- Adding the rest of the PCBS
- Fixing footprints 
- Fixing schematics erros.

* 2026-10-20
- Bench test all circuits. Fix bugs, correct them,

* 2026-11-26
- Working Clock and tested for weeks.

Note: 



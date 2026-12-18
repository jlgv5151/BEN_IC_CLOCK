Markdown
# 74LSxx Series AC-Referenced 12-Hour Digital Clock
### Engineering Manual, Circuit Design & Educational Platform Reference
> **Enclosure:** Fusion 360 3D CAD | **PCB Design:** KiCad 9 | **Logic Family:** 74LS TTL (Transistor-Transistor Logic) | **Power:** Cascaded LM317T → LM7805 Dual-Stage Regulation

---

## 1. Project Overview

This discrete **74LSxx series TTL digital clock** utilizes utility AC mains power as its reference timebase instead of a quartz crystal. Designed from scratch with pure hardware logic, the system features zero microcontrollers, zero software, and zero firmware.

### Key Specifications:
* **Time Format:** 12-Hour display (Hours, Minutes, Seconds) with dedicated AM/PM LED indicator.
* **Mains-Synchronous Timebase:** Derived from an isolated, stepped-down 50 Hz / 60 Hz AC grid signal.
* **Multi-Frequency Test Output:** Selectable 1 Hz, 2 Hz, 3 Hz, and Test LED modes via on-board DIP switch.
* **Dual-Stage Linear Power:** Cascaded LM317T (+10V) and LM7805 (+5V) to distribute thermal load.
* **Isolated Display Drive:** Common-anode 7-segment displays driven directly from the +10V rail, isolating high switching currents from logic rails.
* **Modular Architecture:** Split onto four standardized 90×40mm / 40×90mm PCBs connected via independent modular JST wiring harnesses.
* **Debounced User Controls:** Comparator-based Schmitt trigger button conditioning for Hours, Minutes, and Fast-Set.
* **Integrated On-Board Diagnostics:** Dedicated rail indicators, 1 Hz heartbeat LED, and a built-in LED logic probe test circuit.

---

## 2. History of AC Power Generation & Timekeeping Standards

### Why Use AC Mains for Timekeeping?
Before quartz crystal oscillators became affordable in the 1970s, synchronous electric clocks relied on utility power grids for timekeeping. Power grid operators regulate generator speeds so that over a 24-hour cycle, the cumulative average frequency error is actively corrected to zero. While instantaneous grid frequency drifts slightly by fractions of a hertz depending on instantaneous grid load, over long periods utility AC power remains an exceptionally stable time standard.

### Why 60 Hz vs. 50 Hz?

| Metric | 60 Hz Standard (North America) | 50 Hz Standard (Europe / International) |
| :--- | :--- | :--- |
| **Originators** | George Westinghouse & Nikola Tesla (1890s) | Mikhail Dolivo-Dobrovolsky / AEG (1891) |
| **Historical Reason** | Eliminates visible flicker in carbon arc lamps; optimizes induction motor performance. | Optimized for steam turbine efficiency and decimal/metric system RPM calculations. |
| **Prescaler Division** | $\div 60$ required to generate 1 Hz ($60\text{ Hz} \div 60 = 1\text{ Hz}$) | $\div 50$ required to generate 1 Hz ($50\text{ Hz} \div 50 = 1\text{ Hz}$) |

---

## 3. System Architecture & Interconnect Topology

              [ 120V AC Utility Grid ]
                         │
        [ External Step-Down Transformer (12V AC) ]
                         │
┌──────────────────────────┴──────────────────────────┐
▼                                                     ▼
[ Power Supply Board ]                            [ Timebase / Tick Board ]
Bridge Rectifier (D3)                           - LM339AN Comparator
10,000 µF Reservoir (C1)                        - 74LS90 + 74LS92 (÷60 Prescaler)
LM317T (+10V Display Rail)                      - SW1 (1Hz / 2Hz / 3Hz Mode)
LM7805 (+5V Logic Rail)                         - 1 Hz Heartbeat LED (D2)
Rail LEDs (D4, D6)                                  │
│                                                     ▼ (1 Hz Clock)
│                                               [ Control Debounce Board ]
│                                                 - LM339 Schmitt Trigger
│                                                 - Hours / Minutes / Fast Set
│                                                     │
│                                                     ▼ (Debounced Pulses)
└─────────► [ 12-Hour Logic Board ] ◄─────────────────┘
- 74LS90 + 74LS92 Seconds Counters (÷60)
- 74LS90 + 74LS92 Minutes Counters (÷60)
- 74LS90 + 74LS92 + 74LS85 Hours Counter (1 to 12)
- 74LS74 AM/PM Flip-Flop & Q1 Transistor Driver
- Diagnostic Probe LED (D1 / TP_TEST1)
│
▼
[ Display Interface Connectors ]
- 74LS47 BCD-to-7-Segment Decoders
- Common-Anode Red 7-Segment Displays (+10V Rail)
- AM & PM Indicator LEDs

---

## 4. Module-by-Module Design Documentation

### Module 1: Power Supply Board (`IC_CLOCK_POWER`)
* **Board Revision:** `2026-12-17 V:2.11 IC_CLOCK_POWER`
* **Size:** $90\text{mm} \times 40\text{mm}$ mounting pattern
* **Full-Bridge Rectifier:** `D3` converts 12V AC to pulsating DC.
* **Bulk Filter:** `C1` ($10,000\ \mu\text{F}$) smooths raw DC to approximately $\sim 15.5\text{V} - 16\text{V}$ DC with minimal ripple.
* **Dual-Stage Cascaded Regulation:**
  * **LM317T (U1):** Configured via $R_1\ (240\ \Omega)$ and $RV_1\ (5\text{k}\ \Omega)$ to step $16\text{V}$ down to **$+10\text{V}$ DC**. Powers the common-anode 7-segment displays directly and pre-regulates the input to the 5V stage.
  * **LM7805 (U2):** Steps $+10\text{V}$ down to **$+5\text{V}$ DC** to power sensitive 74LSxx TTL logic.
  * *Thermal Advantage:* Distributing the voltage drop across two stages prevents over-temperature conditions in passive enclosure environments.
* **Connectors:** `J1`–`J4` (`TO_LED1` to `TO_LED4`) route +10V, +5V, and GND to individual display modules. `J7` (`TO_LOGIC`) supplies the 74LSxx logic. `J11` taps the 12V AC signal for frequency reference.
* **Diagnostic Indicators:** `D4` (Yellow) verifies +10V; `D6` (Green) verifies +5V. Both can be disabled via on-board jumpers.

---

### Module 2: Timebase Generation & Prescaler (`IC_CLOCK_TICK`)
* **Board Revision:** `2026-12-17 2.11 IC_CLOCK_TICK`
* **AC Zero-Crossing Detector:** `LM339AN` quad voltage comparator detects when the incoming $12\text{V AC}$ sine wave crosses threshold, producing a sharp $50\text{ Hz}$ or $60\text{ Hz}$ square wave.
* **Divider Chain (60 Hz Configuration):**
  * **74LS92 (U2):** Configured as a divide-by-6 counter, reducing $60\text{ Hz} \to 10\text{ Hz}$.
  * **74LS90 (U3):** Configured as a divide-by-10 decade counter, reducing $10\text{ Hz} \to 1\text{ Hz}$ (one precise pulse per second).
* **Multi-Frequency Selector (SW1):** A 4-position DIP switch allows selecting:
  * **1 Hz:** Normal timekeeping.
  * **2 Hz / 3 Hz:** Accelerated test and diagnostics.
  * **LED ON/OFF:** Toggles the `D2` heartbeat LED.
* **Output Connector:** `J1` (`5v rst 1Hz gnd`) delivers the master clock pulse to the counting logic.

---

### Module 3: 12-Hour Logic & AM/PM State Machine (`IC_CLOCK_LOGIC_12HR`)
* **Board Revision:** `2026-12-17 V:2.32 IC_CLOCK_LOGIC_12HR`
* **Seconds & Minutes (Modulo-60):**
  * Units: `74LS90` decade counter ($0 \to 9$).
  * Tens: `74LS92` divide-by-6 counter ($0 \to 5$).
  * Reset: Gates detect state `6` (binary `0110`), pulsing asynchronous clear to reset to `0000` while sending a carry pulse.
* **12-Hour Rollover Logic ($13 \to 1$):**
  * Unlike standard modulo counters, hours count $1, 2, \dots, 11, 12$ and rollover to $1$.
  * When count reaches $13$ (Tens = `1`, Units = `3`), a `74LS85` 4-bit magnitude comparator and `74LS08` AND gates asynchronously clear the Tens digit to `0` and preset the Units digit to `1` (binary `0001`).
* **AM/PM State Latch:**
  * An `SN74LS74AN` dual D-type flip-flop is wired as a toggle latch ($\bar{Q} \to D$).
  * Triggered precisely at the 11:59:59 $\to$ 12:00:00 transition.
  * Drives `Q1` (NMBT2222A-7-F) open-collector transistor to switch front-panel AM or PM LEDs.
* **Interconnect Buses:** Outputs BCD lines to `LOWSECONDS`, `HIGHSECONDS`, `LOWMINUTES`, `HIGHMINUTES`, `LOWHOURS`, `HIGHHOURS` display connectors.

---

### Module 4: Comparator Button Debouncer (`IC_CLOCK_CTL_339`)
* **Board Revision:** `2026-12-17 V:2.12 IC_CLOCK_CTL_339`
* **Size:** $40\text{mm} \times 90\text{mm}$ mounting pattern
* **Why Debounce?** Mechanical switches bounce for 2–10 ms when pressed. High-speed TTL counters would register dozens of extra pulses, skipping time.
* **LM339 Schmitt Trigger Circuit:**
  * Pull-up resistors hold input lines high until pressed.
  * RC networks ($47\text{k}\ \Omega$ resistors, $0.1\ \mu\text{F}$ and $33\text{ pF}$ capacitors) absorb bounce transients, creating a smooth exponential voltage transition.
  * The `LM339` comparator with positive-feedback hysteresis (Schmitt trigger configuration) snaps the output cleanly from $0\text{V}$ to $5\text{V}$ without oscillation.
* **Controls:** Tactile buttons for **Hours**, **Minutes**, and **Fast-Set/Reset**.

---

## 5. Built-In Educational Diagnostics

The architecture includes a comprehensive on-board, instrument-free troubleshooting suite:

1. **Power Rail Indicators:** `D4` (Yellow, +10V) and `D6` (Green, +5V) isolate power supply faults immediately.
2. **Timebase Heartbeat:** `D2` on the tick board pulses at 1 Hz, verifying comparator and prescaler operation.
3. **Diagnostic Test Points (TP1–TP6):**
   * **TP1:** 1 Hz incoming clock.
   * **TP2:** Seconds carry pulse (every 60 seconds).
   * **TP3:** Minutes carry pulse (every 60 minutes).
   * **TP4:** Rollover pulse state detection.
   * **TP5 / TP6:** AM/PM state transitions.
4. **On-Board Logic Probe (`D1` / `TP_TEST1`):** A dedicated probe LED on the logic board with a test jumper. Connect the jumper to `TP_TEST1` and touch test points to verify pulse propagation without an oscilloscope or multimeter.

---

## 6. Modular Platform Flexibility

Standardized $90\times40\text{mm}$ physical footprints and consistent JST wiring connectors allow swapping modules:

* **DC Input & Battery UPS:** Swap `IC_CLOCK_POWER` for a 12V DC input board with battery backup circuitry to keep time during power outages.
* **Quartz Crystal Timebase:** Swap `IC_CLOCK_TICK` for a 32.768 kHz watch crystal oscillator board (`CD4060` / `74HC4060`) for grid-independent timekeeping.
* **24-Hour International Logic:** Swap `IC_CLOCK_LOGIC_12HR` for a 24-hour binary counter board (rollover at $24 \to 00$).

---

## 7. Operation Guide

* **HOURS SET:** Press and hold the top left button to advance hours.
* **MINUTES SET:** Press and hold the top middle button to advance minutes.
* **FAST SET:** Press and hold the top right button together with Hours or Minutes to advance digits rapidly.
* **AM/PM LED:** Front-panel LEDs indicate the active half of the 12-hour cycle.
How to use this text:
Simply open your GitHub repository in your browser, click Add file 
→
→ Create new file, paste the block above, name it README.md, and save!

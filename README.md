[![Build manufacturing files](https://github.com/TU-Darmstadt-APQ/phase-frequency_detector/actions/workflows/ci.yml/badge.svg)](https://github.com/TU-Darmstadt-APQ/phase-frequency_detector/actions/workflows/ci.yml)

Phase-Frequency Detector
=====================
This repository contains the [KiCad](https://www.kicad.org/) design files of a phase-frequency detector designed for application in optical phase-locked loops (OPLL). The detector compares a beat-note signal with a reference signal and creates an output signal proportional to the phase deviation of the beat-note from the reference. Optionally, the beat-note input can be equipped with a divider (default: 4) for a larger input-frequency range.  The module also comprises a fast analog proportional-derivative controller for high-bandwidth feedback. 

![PCB image](img/phase-frequency_detector.png)

**Features**

- Input frequency range
  - 10 MHz to 1.3 GHz without divider
  - 500 MHz to 8 GHz with divider (NB7V33M, max. +5.5 dBm input)
- Input signal level: -10 dBm to +10 dBm
- Error signal output:
  - Bandwidth 4 MHz (2. order filter)
  - Output voltage ±1 V max. (high-Z)
- PD controller
  - Output voltage ±5 V max. (high-Z)
  - Level adjustable between 4% and 100% via frontpanel trim pot
  - Gain sign adjustable via frontpanel switch
  - Hardware adjustable corner-frequency (default: 0.8 MHz) and gain limit (default: 32 dB)

Changes from the original TU Darmstadt design
---------------------------------------------
This section lists the electronics changes between the last TU Darmstadt version (rev 1.5, commit `fd8afcc`) and the RIKEN RQC version (rev RQC-1.0, commit `5902de4`).

> **⚠ The rack connector is not compatible with the original.** Do not plug an RQC-1.0 board into a Darmstadt-wired rack, or a rev 1.5 board into a Sisyph rack. Either combination shorts supply rails to ground. See [Rack connector](#rack-connector).

**Overview**

| Function | Rev 1.5 | RQC-1.0 | Reason |
|---|---|---|---|
| Phase-frequency detector (U1) | HMC439QS16G | MC100EP40DTG | Obsolete |
| Divider, 1/4 (U6) | HMC365S8G, 5 V | NB7V33M, 2.5 V, **not fitted by default** | Obsolete ; range now up to 8 GHz |
| Error and PD op-amps (U4, U5) | ADA4896-2 | OPA2822 | Sourcing issues. Replacement selected in SPICE. |
| +5 V regulator | LT3045 (U2) | TPS7A4501 (U11); LT3045 optional | Sourcing issues |
| -5 V regulator | LT3094 (U3) | TPS7A3001 (U12); LT3094 optional | Sourcing issues |
| +8 V pre-regulator (U7) | L7808 | UA7808CKCS | Obsolete |
| Rack connector (J4) | DIN 41612, 64 pins (a, c) | DIN 41612, 96 pins (a, b, c), Sisyph pinout | Use in Sisyph SBK racks |
| BNC outputs (J3, J6) | Amphenol B6252HB-NPP3G-50 | Amphenol 031-5540 | Sourcing |
| Lock indicator | None | Red LED (D5) | New function |

The analog switch (ADG1613), output driver (LTC6228), SMA connectors and gain potentiometer are unchanged, but alternatives TMUX6213 and OPA820 are being considered (once again, Analog is hard to buy for me).

### Phase detector and error signal

- **Logic levels:** the MC100EP40 has 5 V ECL outputs instead of the HMC439's outputs. The 200 Ω pull-ups to +5 V are replaced by 274 Ω pull-downs to GND (R4 to R7).
- **Difference amplifier (U4B):**
  - The feedback resistors go from 390 Ω to 750 Ω (R10, R11), to make up for the smaller logic swing.
  - 1 kΩ resistors to GND (R38, R39) bring the common-mode voltage into the OPA2822 input range (previous OpAmp was rail-to-rail).
  - C52 (15 pF) is added to match C20.
  - R8 to R11 and R36 to R39 are 0.1 % parts, for common-mode rejection.
- **Output filter (U4A):** component values are unchanged.
- **Lock LED (D5):** lit when the loop is **not** locked (phase difference above about 80 ps).

### Input divider

The board is assembled **without** the divider by default. The solder jumpers JP1 and JP2 are replaced by a single 0 Ω 0402 resistor (JP1), for a cleaner RF path.

| Configuration | JP1 (0 Ω) | U6, U13, C25, C26, C41 | Beat-note range (per schematic) |
|---|---|---|---|
| No divider (default) | Fitted | Not fitted | 0.05 to 2 GHz |
| Divide by 4 | **Removed** | Fitted | 0.5 to 8 GHz |

- The divider has its own 2.5 V regulator (U13, LP5907).
- Its input range is 200 mVpp (-10 dBm) to 1.2 Vpp (**+5.5 dBm maximum**).
- At low frequency the limit is the edge speed rather than the frequency itself. An amplifier or comparator ahead of the input can help.

### PD controller

- A second 10 kΩ pull-down (R28) is added, so both control lines of the gain-sign switch have a defined level when the switch is in the middle position or disconnected.
- The LTC6228 (U9) feedback now connects to its output net on the board, which makes the chip easier to swap for another op-amp.
- The gain and corner-frequency components are unchanged.

### Power supply

There are 3 options. Be careful of conflicts, choose only one.
- **Bench supply input option:** screw terminal J7 connects straight to the ±5 V rails: pin 1 = -5 V, pins 2 and 3 = GND, pin 4 = +5 V. Do not use it while the board is powered from the rack.
- **±5 V from the rack option:** solder jumpers JP3 (+5 V) and JP4 (-5 V) can take these rails directly from the Sisyph backplane. They are open by default. Close them only if the on-board ±5 V regulators are not fitted.
- **Two regulator options:** the board has footprints for both the TI parts (default) and the original LT parts. Fit **one set only**, because their outputs share the same rails.
  - **-5 V current limit:** the TPS7A3001 supplies 200 mA at most, against 500 mA for the LT3094. 

| Set | Fit |
|---|---|
| TI (default) | U11, U12, R31 to R35, C46 to C51 |
| LT (original) | U2, U3, R1, R2, C3, C4, C7, C8, C11, C12 |

### Rack connector

J4 is now a 96-pin TE 650947-5 with the Sisyph slave-slot pinout.

| Rail | Rev 1.5 pins (rows a, c) | RQC-1.0 pins (rows a, b, c) |
|---|---|---|
| +15 V | 1, 2, 3 | 27 |
| -15 V | 30, 31, 32 | 31 |
| GND | 15, 16, 17, 18 | 24, 28, 32 (AGND) |
| +5 V | Not used | 2 (through JP3) |
| -5 V | Not used | 10 (through JP4) |

All other pins are unconnected on the board, including the backplane's digital ground (DGND), +24 V, chassis, switched supplies and digital lines.

### PCB layout

- Same board size (160 × 100 mm), two-layer 1.6 mm FR4 stackup, and positions for the front-panel connectors and potentiometer.
- The input and output RF lines are now 50 Ω grounded coplanar waveguides (1.1 mm wide, 0.2 mm gap) instead of 0.25 mm tracks. They narrow near the chips and are free of solder mask.
- Ground is improved with via stitching, via fences.
- Supply tracks are wider and use more vias.
- Small capacitors in the RF path are now 0402 instead of 0603.
- Copper is kept 0.5 mm from the board edge, following manufacturer feedback. The RF and edge rules are stored in `KiCad/phase-frequency_detector.kicad_dru`.

### Not updated yet

- The files in `frontpanel/` still describe the original panel, which has no opening for the lock LED (D5).
- The PCB and assembly pictures in this README show the original version.

Assembly
---------------

![case](frontpanel/assembly.png)

The PCB is placed in a standard 19''-rack mount unit. Use the [switch breakout board](https://github.com/TU-Darmstadt-APQ/phase-frequency_detector_switch_breakout) for connecting the frontpanel switch of the PD controller. See `frontpanel/` folder for drawings and frontpanel artwork.

 Design Files
-------------------
The design files can be found on the [releases](../../releases) page and include the following resources:

- Schematics as a PDF
- Gerber files
- Pick & place position files
- Bill of materials as a CSV file and also as an interactive HTML version

The latest revision of those files can be found [here](../../releases/latest).

Related work
--------------------
T. Preuschoff, *Laser Technologies for Applications in Quantum Information Science*, Ph.D. thesis, TU Darmstadt, 2023, [https://tuprints.ulb.tu-darmstadt.de/23242/](https://tuprints.ulb.tu-darmstadt.de/23242/)

Requirements
----------------------
- Dual power supply
   - +15 V (0.35 A typ.)
   - \- 15 V (0.15 A typ.)
- 19-inch rack mount (e.g. [Fischer Elektronik BGT384](https://www.fischerelektronik.de/web_fischer/en_GB/cases/N05.1/19%22%20subracks/$catalogue/fischerData/PR/BGT384_180/search.xhtml))

License
-----------

This work is released under the CERN OHL v.1.2
See www.ohwr.org/licenses/cern-ohl/v1.2 or the included LICENSE file for more information.

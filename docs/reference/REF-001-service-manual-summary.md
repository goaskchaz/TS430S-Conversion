# Kenwood TS-430S Service Manual — Technical Summary
Reference REF-001 | 1983 | Trio-Kenwood Corporation | 56 pages
Source: user-supplied ts430s-service-manual.pdf. Original PDF upload remains pending.

## Overview
The factory manual is the primary engineering reference for all four conversion phases. It includes specifications, circuit descriptions, semiconductor data, parts lists, board layouts, schematics, disassembly, adjustments, level and block diagrams, and accessory documentation.

## Page guide
| Pages | Content |
|---|---|
| 2 | Specifications |
| 3–9 | Circuit description |
| 9–15 | Semiconductor data |
| 16–23 | Parts list |
| 24–25 | Switch, encoder, display and relay board |
| 26–27 | RF unit |
| 28–29 | IF unit |
| 30–31 | PLL unit |
| 32–33 | Control unit |
| 34 | Final and filter units |
| 35–38 | Disassembly and packing |
| 39–49 | Adjustment and testing |
| 50–51 | Level and block diagrams |
| 52–56 | FM-430, PS-430, MB-430, SP-430 accessories |

## Original architecture
General coverage receiver 150 kHz–30 MHz; amateur HF transmit bands 160–10 m; USB, LSB, CW, AM and optional FM. Double conversion at 48.055 MHz and 8.830 MHz, with 455 kHz third IF for FM. Master oscillator 36 MHz; nominal supply 13.8 VDC; antenna impedance 50 ohms; 10/100 Hz tuning steps. Original front-panel controls feed digital control, which coordinates PLL, RF and IF systems. Audio, final amplifier and filter units complete the radio architecture (pp. 2–8, 51).

## Assembly catalog
| ID | Assembly | Part number | Pages |
|---|---|---|---|
| ASM-001 | Switch | X41-1470-00 | 24 |
| ASM-002 | Encoder | J25-3141-04 | 25 |
| ASM-003 | Display | X54-1710-00 | 25 |
| ASM-004 | RF | X44-1510-11 | 26–27 |
| ASM-005 | IF | X48-1370-00 | 28–29 |
| ASM-006 | PLL | X50-1910-00 | 30–31 |
| ASM-007 | Control | X53-1290-00 | 32–33 |
| ASM-008 | 100W Final | X45-1280-00 | 34 |
| ASM-009 | Filter | X51-1290-00 | 34 |
| ASM-010 | Relay board | TBD | 25 |
| ASM-011 | Optional FM | X48-1340-01 | 52–53 |
| ASM-012 | PS-430 AVR | X43-1440-00 | 54–55 |

## Digital control analysis
Pages 7–9 and 32–33 are the priority for Phase 1. Original components include µPD8049C-279 microprocessor, µPD8243C I/O expanders, TC4512BP selectors, µPD5101LC CMOS RAM, TC4011BP logic, diode matrix, lithium backup battery, encoder interface and display timing circuitry. Proposed replacements include MCU GPIO, input scanning, EEPROM/FRAM, timer-based display control and encoder decoding. Figure 4 and tables 8–10 provide the starting signal map for mode/band, memory/function, encoder, scan/hold/step, microphone UP/DOWN, display, PLL and radio control.

The Control Unit also contains oscillator circuitry. Investigate partial digital replacement first, retaining necessary oscillator and analog functions. A modular replacement with a separate legacy oscillator/interface board is an alternative. Neither approach is validated.

## HMI
Preserve original face, controls, analog meter and FTP907 display (p.25). Document digit/segment mapping, driver voltages and currents, multiplex timing, indicators, switch matrix, rotary switch positions, encoder direction and timing, analog potentiometers and meter calibration. Use mechanical drawings pp.36–37 and encoder adjustment p.42.

## Phase 1 functional acceptance tests
Adapt factory microprocessor operation checks pp.46–47:
| ID | Test |
|---|---|
| MCU-T01 | Reset |
| MCU-T02 | Band selection |
| MCU-T03 | Tuning dial |
| MCU-T04 | Memory write |
| MCU-T05 | Memory recall (1) |
| MCU-T06 | Memory recall (2) |
| MCU-T07 | Memory shift |
| MCU-T08 | Memory scan |
| MCU-T09 | Program scan |
| MCU-T10 | A/B VFO |
| MCU-T11 | Microphone UP/DOWN |
| MCU-T12 | Frequency lock |

## Diagnostic equipment
Factory list p.39: DC voltmeter and ammeter, RF and AF voltmeters, AF generator and dummy load, oscilloscope, sweep generator, standard signal generator, frequency counter, noise generator, RF dummy load, power meter, spectrum analyzer, directional coupler and power supply. Proposed additions: logic analyzer, MCU programmer/debugger, current-limited bench supply and digital interface fixtures.

## Phase applications
| Phase | Application | Priority pages |
|---|---|---|
| 1 | Digital control, HMI, PLL interfaces and factory behavior | 7–9, 24–25, 30–33, 42, 46–47 |
| 2 | RF/IF/PLL/PA/filter upgrades and baseline measurements | 2–6, 26–34, 39–45, 50–51 |
| 3 | Evaluate modern features against original modes, filters and controls | 2–9, 46–47, 51–53 |
| 4 | Assess SDR integration and reuse of mechanical, HMI, filter and protection systems | 24–25, 34–38, 50–51 |

## Proposed engineering documents
- ENG-001 Original radio system architecture
- ENG-002 Electronic assembly catalog
- ENG-003 Original digital control architecture
- ENG-004 Original HMI function specification
- ENG-005 Interface Control Document (ICD)
- ENG-006 Original semiconductor inventory
- ENG-007 MCU replacement component selection
- ENG-008 Phase 1 functional test specification
- ENG-009 Original radio diagnostic procedures
- ENG-010 Original radio performance baseline

Next priority: ENG-003. Determine digital/analog partition and verify interfaces before designing hardware.

## Limitations
The source is an image-based scan. Exact component values, pinouts, logic levels, timing and donor board revisions require verification. This is an engineering summary, not a validated wiring specification. Proposed IDs and replacement strategies are project planning decisions.

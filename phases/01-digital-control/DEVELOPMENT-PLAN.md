# Phase 1 — Digital Control Conversion
Engineering Development Plan | TS430S-P1-EDP-001 | Revision 0.1 | 2026-12-22 | Preliminary draft

## 1. Purpose and scope
Replace obsolete digital control processing and memory in Radio 1 with an MCU while retaining the factory appearance, display, switches, knobs, encoder, analog meter and operating experience. Retain original RF, IF, PLL, oscillator, audio, PA and filter functions. Prefer reversible adapters and existing mounting points. Preserve Radio 1 as a reference for subsequent phases.

## 2. References and constraints
REF-001 Kenwood TS-430S Service Manual (1983), pp. 7–9, 24–25, 30–33, 42, 46–47; root REQUIREMENTS.md and CATALOG.md. Verify donor board revisions and electrical characteristics. No hardware design is validated. Avoid digital RF interference; use filtered power, shielding, grounding and hardware TX inhibit. Preserve original protection and test into a rated dummy load before antenna use.

## 3. Architecture
Original switches, encoder and display connect through protected input, encoder and display interfaces to an MCU with nonvolatile memory. A legacy radio interface supplies verified PLL programming and band/control signals. Retain necessary analog and oscillator circuits on the original Control Unit. Keep analog gain and meter circuits initially unchanged.

## 4. Development stages
| Stage | Activity | Deliverable |
|---|---|---|
| 1.01 | Donor inventory and baseline | Condition report |
| 1.02 | Original architecture analysis | System diagrams |
| 1.03 | Reverse engineering | Signal catalog and ICD |
| 1.04 | MCU selection | Controller specification |
| 1.05 | Standalone bench | Prototype platform |
| 1.06 | Display interface | Original display operational |
| 1.07 | Switch and encoder interface | HMI prototype |
| 1.08 | Control firmware | Original behavior |
| 1.09 | PLL interface | Verified frequency control |
| 1.10 | Radio integration | RX then protected TX |
| 1.11 | Permanent PCB | Replacement assembly |
| 1.12 | Verification | Test report and release |

## 5. Original assembly analysis
Control X53-1290-00 (pp.32–33): digital logic, memory and oscillators. Display X54-1710-00 (p.25): digit/segment mapping, drive levels and timing. Switch X41-1470-00 (p.24): switch matrix and analog controls. Encoder J25-3141-04 (p.25,42): quadrature and timing. PLL X50-1910-00 (pp.30–31): divider data, clock, band codes and lock. Inventory serial number, revisions, repairs, photographs and baseline receiver/transmitter performance.

## 6. Interface control
Record signal ID, assembly, connector, pin, original signal name, direction, type, measured voltage, timing, function, MCU assignment, protection and verification status. Capture original signals passively before driving them. Do not connect unknown voltage signals directly to MCU pins.

## 7. MCU and development bench
Arduino Mega 2560 is the proposed initial prototype; Nano, Pico 2, STM32, Teensy 4.1 and ESP32-S3 remain alternatives. Final selection depends on I/O, timing, memory, electrical compatibility and RF noise. Build a standalone bench with original or spare display, encoder and switch fixture. Preliminary BOM: MCU, breadboard, buffers, level converters, GPIO expanders, EEPROM/FRAM, adapter connectors, current-limited supply, oscilloscope, logic analyzer and watchdog/interlock. Select actual interface parts after measurements.

## 8. HMI and firmware
Preserve factory appearance and behavior. Develop modular Radio, Frequency, VFO, PLL, Band, Mode, Display, Encoder, Switch, Memory, Scan, Transmit, Protection and Diagnostic controllers. Reproduce original tuning steps, VFO A/B, band/mode selection, memory, scan, hold, lock, microphone UP/DOWN, audible feedback and settings retention where supported by the donor. Verify exact factory behavior against REF-001. First milestone: independently operate the original display and encoder with the prototype MCU.

## 9. PLL and integration
Capture data at known frequencies; determine divider calculations, data/clock/enable timing, band codes and lock signals. Verify oscillator output with frequency counter. Integrate receive-only first; enable protected TX only after verification. Hardware inhibit must default safe during reset, invalid tuning, loss of lock or controller failure.

## 10. Hardware alternatives and PCB
A: daughterboard replacing selected digital functions (investigate first). B: separate MCU with retained legacy circuitry and adapter harnesses. C: full replacement PCB reproducing required legacy oscillator/interface functions. Final choice after analysis. KiCad PCB sections: MCU, filtered power, memory, display, switches, encoder, PLL, band/mode, TX/RX, protection, programming and test points. No irreversible modifications without documented approval.

## 11. Verification and acceptance
Use factory microprocessor checks pp.46–47: reset, band, dial, memory write/recall/shift, memory/program scan, A/B, microphone UP/DOWN and lock. Verify original appearance, all original controls, display, frequency accuracy, PLL lock, receiver sensitivity and noise, transmitter power and spectral purity, absence of unacceptable MCU interference, fault-safe TX inhibit and complete documentation. Establish quantitative limits from service specifications and baseline before integration. Use authorized bands and rated dummy load for TX testing.

## 12. Schedule
Illustrative 24-week part-time plan: research weeks 1–4; reverse engineering 3–8; bench 5–8; HMI 7–12; firmware 8–16; PLL 11–17; integration 16–20; PCB 18–22; final tests 22–24. Not a deadline; dependencies and verification gates override dates.

## 13. Risks and open decisions
Donor condition, board revisions, digital/analog partition, display drive, PLL protocol, final MCU, interface components, RF interference, mechanical fit, budget and acceptance limits remain open. Mitigate through passive measurements, staged bench tests, reversible adapters and documented decisions.

## 14. Deliverables and documentation
Operational Radio 1, original appearance, reusable controller architecture and firmware, ICD, schematics, PCB, BOM, test bench, verification report and build log. Supporting documents: SRS, SAD, SDD, ICD, HDS, FDS, BOM, VTP, VTR, DTP and ADR. Store under phases/01-digital-control/ with hardware, firmware, diagnostics, tests, photos and build-log directories as needed.

## 15. Revision history
0.1 — 2026-12-22 — Initial preliminary EDP; all stages planned.
# Phase 1 — Digital Control Conversion
Engineering Development Plan | TS430S-P1-EDP-001 | Revision 0.2 | 2026-12-22 | Preliminary COTS-first baseline

## 1. Purpose and scope
Functionally replace obsolete digital control processing and memory in Radio 1 with an MCU while retaining the factory appearance, display, switches, knobs, encoder, analog meter and operating experience. Retain original RF, IF, PLL, oscillator, audio, PA and filter functions. Prefer reversible adapters and existing mounting points. Preserve Radio 1 as a reference for subsequent phases.

## 2. References and constraints
REF-001 Kenwood TS-430S Service Manual (1983), pp. 7–9, 24–25, 30–33, 42, 46–47; root REQUIREMENTS.md and CATALOG.md. Verify donor board revisions and electrical characteristics. No hardware design is validated. Avoid digital RF interference; use filtered power, shielding, grounding and hardware TX inhibit. Preserve original protection and test into a rated dummy load before antenna use.

## 3. COTS-first architecture
Use the existing Arduino Mega 2560 and evaluate DFRobot DFR0921 terminal shield as the prototype interface distribution board (IDB) with integrated power conversion. Add a small radio-specific interface assembly for display drive, buffering, level translation, termination and independent TX inhibit. Retain necessary analog and oscillator circuits on the original Control Unit.
The IDB routes original digital HMI and radio control/status signals to new modules or retained boards. Microphone, speaker, headphone, RF, IF and high-current PA supply paths bypass it; PTT control may be interfaced separately. Original analog gain and meter circuits remain unchanged.
Provide a protected, fused, filtered branch from nominal 13.8 VDC to regulated 5 V and, if needed, 3.3 V. Verify shield schematic, actual rail capacity, supply tolerance, transients, backfeed prevention and RF noise before connection. Separate power distribution board if integrated regulator is inadequate.

## 4. Streamlined development stages
| Stage | Activity | Deliverable |
|---|---|---|
| 1.01 | Donor inventory, baseline and passive signal identification | ICD and signal disposition register |
| 1.02 | COTS evaluation and standalone bench assembly | Verified prototype power and controller |
| 1.03 | Front-panel integration | Original display, switches and encoder working |
| 1.04 | Original radio interface integration | Verified PLL and receive-only control |
| 1.05 | Firmware, independent protection and staged tests | Functional replacement controller |
| 1.06 | Permanent installation and verification | Test report and release |

## 5. Original assembly analysis
Control X53-1290-00 (pp.32–33): digital logic, memory and oscillators. Display X54-1710-00 (p.25): digit/segment mapping, drive levels and timing. Switch X41-1470-00 (p.24): switch matrix and analog controls. Encoder J25-3141-04 (p.25,42): quadrature and timing. PLL X50-1910-00 (pp.30–31): divider data, clock, band codes and lock. Inventory serial number, revisions, repairs, photographs and baseline receiver/transmitter performance.

## 6. Interface control
Record signal ID, assembly, connector, pin, original signal name, direction, type, measured voltage, timing, function, MCU assignment, protection, signal disposition and verification status. Dispositions: pass-through, new routing, shared, conditioned, emulated, terminated, pull-up, pull-down, isolated, no connection, test point or reserved. Determine each from circuit requirements; never ground unidentified signals. Capture original signals passively before driving them. Do not connect unknown voltage signals directly to MCU pins.

## 7. MCU and development bench
Use existing Mega 2560, onboard EEPROM, GPIO, interrupts, serial/USB and watchdog initially. DFRobot DFR0921 is the preferred shield candidate, not a verified drop-in replacement. Add GPIO expansion (MCP23017/MCP23S17), external memory, buffers or level translators only when measured requirements justify them. Generic bidirectional level shifters are not universal interfaces. Build a standalone bench with original or spare display, encoder, switch fixture, current-limited supply, oscilloscope and logic analyzer. Independent hardware TX inhibit is mandatory regardless of MCU watchdog. Final MCU remains open pending fit, timing and EMC tests.
See [COTS module catalog](MODULE-CATALOG.md).

## 8. HMI and firmware
Preserve factory appearance and behavior. Develop modular Radio, Frequency, VFO, PLL, Band, Mode, Display, Encoder, Switch, Memory, Scan, Transmit, Protection and Diagnostic controllers. Reproduce original tuning steps, VFO A/B, band/mode selection, memory, scan, hold, lock, microphone UP/DOWN, audible feedback and settings retention where supported by the donor. Verify exact factory behavior against REF-001. First milestone: independently operate the original display and encoder with the prototype MCU.

## 9. PLL and integration
Capture data at known frequencies; determine divider calculations, data/clock/enable timing, band codes and lock signals. Verify oscillator output with frequency counter. Integrate receive-only first; enable protected TX only after verification. Hardware inhibit must default safe during reset, invalid tuning, loss of lock or controller failure.

## 10. Hardware alternatives and PCB
A: daughterboard replacing selected digital functions (investigate first). B: separate MCU with retained legacy circuitry and adapter harnesses. C: full replacement PCB reproducing required legacy oscillator/interface functions. Final choice after analysis. Defer custom PCB until prototype verification; a harness or small adapter may suffice. If needed, KiCad PCB sections: MCU, filtered power, memory, display, switches, encoder, PLL, band/mode, TX/RX, protection, programming and test points. No irreversible modifications without documented approval.

## 11. Verification and acceptance
Use factory microprocessor checks pp.46–47: reset, band, dial, memory write/recall/shift, memory/program scan, A/B, microphone UP/DOWN and lock. Verify original appearance, all original controls, display, frequency accuracy, PLL lock, receiver sensitivity and noise, transmitter power and spectral purity, absence of unacceptable MCU interference, fault-safe TX inhibit and complete documentation. Establish quantitative limits from service specifications and baseline before integration. Use authorized bands and rated dummy load for TX testing.

## 12. Schedule
Illustrative 24-week part-time plan: research weeks 1–4; reverse engineering 3–8; bench 5–8; HMI 7–12; firmware 8–16; PLL 11–17; integration 16–20; permanent assembly 18–22; final tests 22–24. Not a deadline; dependencies and verification gates override dates.

## 13. Risks and open decisions
Donor condition, board revisions, digital/analog partition, display drive, PLL protocol, final MCU, interface components, RF interference, mechanical fit, budget and acceptance limits remain open. Mitigate through passive measurements, staged bench tests, reversible adapters and documented decisions.

## 14. Deliverables and documentation
Operational Radio 1, original appearance, reusable controller architecture and firmware, ICD, signal disposition register, schematics, interface assembly, BOM, test bench, verification report and build log. Supporting documents: SRS, SAD, SDD, ICD, IDB specification, CMEC, HDS, FDS, BOM, VTP, VTR, DTP and ADR. Store under phases/01-digital-control/ with hardware, firmware, diagnostics, tests, photos and build-log directories as needed.

## 15. Revision history
0.1 — 2026-12-22 — Initial preliminary EDP; all stages planned.

0.2 — 2026-12-22 — Adopt COTS-first functional replacement, streamlined six-stage plan, digital-only IDB and regulated power branch; hardware compatibility unverified.

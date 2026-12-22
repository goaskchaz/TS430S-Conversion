# Project requirements — v0.3
Date: 2026-12-22 | Status: initial planning baseline

## Common requirements
| ID | Requirement | Verification |
|---|---|---|
| SYS-01 | Use a separate TS-430S for each phase; retain previous builds as reference platforms. | Inventory and serial-number records |
| SYS-02 | Preserve original face, controls, lettering and enclosure in phases 1–2; preserve recognizable look and tactile operation in phases 3–4. | Photos and control-function checklist |
| SYS-03 | Prefer reversible adapters, original mounting points and connectors; document exceptions before modification. | Mechanical inspection |
| SYS-04 | Use modular, documented hardware and firmware with versioned interfaces. | Design review |
| SYS-05 | Record as-found condition, board revisions, baseline RF measurements and faults before conversion. | Baseline test report |
| SYS-06 | Provide filtered power, grounding, shielding, signal protection and verified logic levels. | Electrical and receiver noise tests |
| SYS-07 | Hardware TX inhibit shall default safe at startup, reset, loss of valid tuning/lock or controller fault; retain applicable PA protection. | Fault injection with rated dummy load |
| SYS-08 | Transmit only within authorized bands, modes and applicable emission limits; validate filtering, spectral purity and power before antenna use. | RF test report |
| SYS-09 | Maintain BOM, schematics, wiring, firmware, calibration, test results, risks and change history per build. | Documentation review |
| SYS-10 | Set measurable acceptance limits from service specifications and baseline measurements before implementation; document any approved deviations. | Requirements review |

## Phase 1 — Radio 1: MCU digital control conversion
- P1-01: Retain original front panel, frequency display, buttons, switches, tuning encoder, analog meter and analog gain controls.
- P1-02: Replace obsolete digital processing and memory with MCU firmware; reproduce original VFO, tuning, band selection, memory, lock and other original digital functions.
- P1-03: Retain original PLL, RF, IF, audio, PA and filter circuitry; retain any necessary nondigital circuitry on the control board.
- P1-04: Map connectors, voltages, timing, display multiplexing, switch matrix, encoder and PLL protocols before driving signals.
- P1-05: Prototype with Arduino Mega 2560 as a candidate; final MCU and driver choices remain open.
- P1-07: Prefer COTS functional replacement; use existing Mega and evaluate DFR0921 terminal shield; add modules only as needed.
- P1-08: IDB routes digital control/status and protected regulated power; original microphone/speaker/headphone audio, RF/IF and high-current PA paths bypass IDB.
- P1-09: Document every signal disposition and verify voltage, timing, termination, power capacity and RF noise; independent hardware TX inhibit remains mandatory.
- P1-06: Test standalone HMI, then receive-only operation, then protected TX.
- Exit gate: original control behavior and appearance verified; receiver and transmitter meet agreed baseline/service limits; safe fault behavior demonstrated.

## Phase 2 — Radio 2: Functional electronics modernization
- P2-01: Reuse validated Phase 1 MCU/HMI architecture and original front panel.
- P2-02: Replace all original internal radio-processing assemblies with new electronics; commercial modules and proven designs preferred.
- P2-03: Preserve original external interfaces, nominal 13.8 VDC input, 100W nominal RF output (mode-specific ratings), 50-ohm antenna, original bands, receiver coverage and modes.
- P2-04: Internal IF, synthesis, components and supply rails are flexible; conventional non-SDR baseline.
- P2-05: Verify original performance, RF emissions, current budget, thermal behavior and independent hardware protection.
- Exit gate: functional equivalence, complete replacement, verified RF and safety performance and documentation.
- [Phase 2 EDP](phases/02-radio-modernization/DEVELOPMENT-PLAN.md)

## Phase 3 — Radio 3: Enhanced modern transceiver
- P3-01: Incorporate validated phase 1 and 2 designs while retaining classic appearance and tactile controls.
- P3-02: Evaluate expanded memories, tuning steps, scanning, CAT/USB, digital-mode audio interface, DSP filtering/noise reduction, CW features and additional operating modes.
- P3-03: Select features after feasibility and regulatory review; no new mode is committed until approved.
- P3-04: Provide intuitive secondary functions without compromising basic operation; document control mapping.
- Exit gate: approved feature set passes functional, RF, usability and safety tests.

## Phase 4 — Radio 4: SDR conversion
- P4-01: Evaluate SDR receiver/transmitter modules, MCU HMI bridge and optional SBC/host processing.
- P4-02: Preserve original look and feel; physical tuning, mode, volume and transmit controls remain usable.
- P4-03: Evaluate reuse of enclosure, RF filters, PA and protection only after electrical compatibility review.
- P4-04: Provide optional monitor if needed for spectrum/waterfall, configuration or advanced operation; prefer external monitor to irreversible face changes.
- P4-05: Validate latency, dynamic range, clock stability, RF emissions, TX/RX isolation and safe behavior on host/link failure.
- Exit gate: validated SDR operation, classic HMI, approved monitor arrangement and full RF/safety test report.

## Open engineering decisions
Exact donor radios and board revisions; control-board partition and pinouts; final MCU; display driver; phase 2 module selection and external interface limits; phase 3 feature set; SDR architecture and module selection; monitor; budget and quantitative acceptance thresholds. No wiring or hardware design is validated yet.

## Reference
[Kenwood TS-430S service manual (candidate reference)](https://www.qsl.net/sp9hzx/img/servmants430.pdf). Verify manual revision and applicability to each donor.

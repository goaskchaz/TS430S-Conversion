# Phase 2 - Functional Electronics Modernization
Engineering Development Plan | TS430S-P2-EDP-001 | Revision 0.1 | 2026-12-22 | Planning baseline

## 1. Purpose and scope
Build a new 100W HF transceiver inside a second Kenwood TS-430S enclosure. Preserve original appearance, tactile controls, external interfaces and operating performance. Reuse the validated Phase 1 MCU/HMI architecture, adapting its firmware to new electronics. Replace all original internal radio-processing boards; original enclosure and HMI hardware may remain. Radio 1 remains a reference.

## 2. External requirements
EXT-001: nominal 13.8 VDC input; verify original voltage tolerance, current and connector.
EXT-002: nominal 100W RF output in SSB (PEP) and CW; preserve original mode-specific ratings.
EXT-003: 50-ohm antenna interface.
EXT-004: original amateur HF transmit bands, 160 through 10 meters.
EXT-005: general receiver coverage 150 kHz to 30 MHz.
EXT-006: USB, LSB, CW, AM and optional FM capability.
EXT-007: original microphone, CW key, speaker, headphone and accessory interfaces.
EXT-008: original front panel, display appearance, analog meter and control behavior.
EXT-009: original enclosure and mounting envelope.
EXT-010: meet applicable original RF performance and regulatory emission limits.
Targets are planning requirements; verify exact ratings, pinouts and tolerances against REF-001 and donor measurements before design freeze.

## 3. Internal design freedom
No requirement to reproduce original IF frequencies, conversion stages, oscillator circuits, semiconductor types, board layouts or internal connectors. Conventional non-SDR architecture is the Phase 2 baseline; SDR conversion belongs to Phase 4. Internal supply rails may differ if the original external power interface, current budget, thermal limits and RF noise requirements are satisfied. A higher-voltage PA with internal conversion is an option, not a selection.

## 4. Modular architecture
Original HMI -> Phase 1 MCU -> new HF transceiver core/exciter. TX path: exciter -> linear 100W PA -> rated output filters -> TX/RX switching and antenna. RX path: antenna switching -> receiver core -> audio output. Power and protection serve all modules; independent hardware TX inhibit defaults safe.
MOD-001 MCU/HMI controller; MOD-002 HF receiver/exciter; MOD-003 frequency synthesizer; MOD-004 100W linear PA; MOD-005 RF filters and antenna switching; MOD-006 audio; MOD-007 power conversion/distribution; MOD-008 protection/monitoring; MOD-009 interface board. Functions may be combined in existing modules.

## 5. Sourcing and evaluation
Preference: assembled commercial modules, commercial kits, proven open-source hardware, custom adapters, then custom circuits only when necessary. Evaluate coverage, modes, drive levels, gain, impedance, linearity, noise, control interfaces, supply current, cooling, dimensions, documentation, availability and cost. An integrated low-power conventional transceiver core plus 100W PA is a candidate, not a selected design. No known candidate is assumed to meet every requirement. Do not purchase until compatibility review.

## 6. Development stages
2.01 Record donor condition, external interfaces and original performance.
2.02 Establish external ICD and quantitative acceptance limits.
2.03 Evaluate commercial modules and select architecture.
2.04 Integrate Phase 1 MCU and validate low-power receiver/exciter on bench.
2.05 Integrate 100W PA, filters, switching, power and independent protection.
2.06 Verify RF performance into rated dummy load; calibrate and test faults.
2.07 Install in original enclosure; verify thermal, EMC and HMI performance.
2.08 Complete verification report, BOM, schematics, firmware and release baseline.

## 7. Verification and safety
Compare original and replacement receiver sensitivity, selectivity, dynamic range, frequency stability, audio quality, TX power, linearity, harmonics, spurious emissions, current and thermal performance. Verify all original external controls and connectors. Test hardware inhibit on reset, invalid tuning, controller fault, overcurrent, overtemperature and excessive reflected power. Use rated dummy load and appropriate RF instrumentation; transmit only within authorized bands and modes. No antenna use until RF and protection checks pass. Acceptance thresholds must be documented before implementation.

## 8. Engineering documents
TS430S-P2-EDP-001 Engineering Development Plan (this document).
TS430S-P2-SRS-001 System Requirements Specification.
TS430S-P2-ICD-001 External Interface Control Document.
TS430S-P2-CMEC-001 Commercial Module Evaluation Catalog.
TS430S-P2-SAD-001 System Architecture Description.
TS430S-P2-BOM-001 Bill of Materials.
TS430S-P2-VTP-001 Verification Test Plan.
Supporting documents are planned, not yet created.

## 9. Risks and exit gate
Open: suitable conventional core with full coverage/modes, clean 100W PA, original supply current budget, filter ratings, enclosure fit, cooling, RF interference, cost and exact original specifications. No hardware selected or validated. Exit gate: new internal electronics, original external functionality, verified mode-specific RF output and performance, safe fault behavior and complete documentation. Phase 3 builds on validated Phase 2 results.

## 10. Revision history
0.1 - 2026-12-22 - Initial functional replacement baseline; supersedes selective-upgrade concept.
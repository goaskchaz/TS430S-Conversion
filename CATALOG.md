# Living project catalog
Initial entry: 2026-12-22 | Version 0.3

## Phase register
| ID | Donor | Scope | Status | Dependency |
|---|---|---|---|---|
| P1 | Radio 1 | COTS-first MCU control, digital IDB, original face and RF | Planned | Baseline and interface analysis |
| P2 | Radio 2 | New modular 100W radio electronics, original external interfaces and face | Planned | P1 validated |
| P3 | Radio 3 | P1/P2 plus modern modes and features, classic look | Planned | P2 validated |
| P4 | Radio 4 | SDR modules, classic look, monitor if needed | Planned | Prior lessons and SDR feasibility |

## Workstream register
| ID | Area | Initial deliverable | Status |
|---|---|---|---|
| W01 | Donor inventory | Serial numbers, condition, board revisions | Planned |
| W02 | Reference library | Service manuals, schematics, datasheets | Planned |
| W03 | Original architecture | Board and signal inventory | Planned |
| W04 | Interfaces | Connector/pinout and timing ICD | Planned |
| W05 | HMI | Display, switches, encoder and meter mapping | Planned |
| W06 | MCU firmware | Modular control and test harness | Planned |
| W07 | Hardware | Interface PCB, power and harness | Planned |
| W08 | RF/IF/audio | Baseline and replacement module studies | Planned |
| W09 | Safety/EMC | TX interlock, protection, noise and emissions | Planned |
| W10 | Modern features | Feature feasibility and prioritization | Planned |
| W11 | SDR | Module trade study and host/HMI architecture | Planned |
| W12 | Mechanical | Mounting, shielding and reversibility | Planned |
| W13 | Procurement | BOM, cost and sourcing per radio | Planned |
| W14 | Verification | Test plans, calibration and results | Planned |
| W15 | Configuration | Revisions, releases, decisions and risks | Planned |

## Proposed repository organization
Paths below are planned, not yet populated.
- docs/reference/ — reference index and source links
- docs/interfaces/ — interface control documents
- docs/decisions/ — architecture decisions and risk register
- common/ — reusable firmware, hardware and test utilities
- phases/01-digital-control/
- phases/02-radio-modernization/
- phases/03-modern-features/
- phases/04-sdr/
- Each phase: requirements, hardware, firmware, BOM, tests, build log and photos.

## Initial backlog
- [ ] Inventory Radio 1 and confirm service manual revision.
- [ ] Record original control functions and baseline performance.
- [ ] Identify control, display, switch, encoder and PLL assemblies.
- [ ] Create interface control document and safe bench test plan.
- [ ] Prototype standalone MCU HMI.
- [ ] Define phase 1 acceptance thresholds before integration.

## Decision and change log
| Date | ID | Decision/status |
|---|---|---|
| 2026-12-22 | D001 | Four separate donor radios; progressive modernization. |
| 2026-12-22 | D002 | Original face for P1/P2; classic look and feel for P3/P4; optional monitor for P4. |
| 2026-12-22 | D003 | Arduino Mega 2560 proposed for initial prototyping; final hardware TBD. |
| 2026-12-22 | D004 | Phase 2 complete internal radio electronics replacement; original external interfaces and nominal 100W/13.8 VDC retained; COTS-first. |

| 2026-12-22 | D005 | Phase 1 COTS-first baseline: existing Mega, DFR0921 candidate, digital IDB and regulated power branch; audio/RF/IF/PA bypass. |

Update this catalog when a workstream changes status, a decision is approved or a new deliverable is committed. Status vocabulary: Planned, In progress, Blocked, In review, Verified, Deferred. Link completed artifacts and test evidence; do not mark a phase verified without its exit gate.

## Reference register
- [REF-001 — Kenwood TS-430S Service Manual: engineering overview](docs/reference/REF-001-service-manual-overview.md). 1983, 56 pages. Reviewed; original PDF upload pending.

- [REF-001 — Standalone technical summary](docs/reference/REF-001-service-manual-summary.md): assembly catalog, architecture, digital control, HMI, factory tests, diagnostic equipment and proposed engineering documents.

## Phase 1 engineering development plan
- [TS430S-P1-EDP-001, revision 0.2](phases/01-digital-control/DEVELOPMENT-PLAN.md) — COTS-first preliminary master plan. PDF publication to be uploaded separately.

- [Phase 1 COTS module catalog](phases/01-digital-control/MODULE-CATALOG.md) — provisional candidates.

## Phase 2 engineering development plan
- [TS430S-P2-EDP-001 revision 0.1](phases/02-radio-modernization/DEVELOPMENT-PLAN.md) — functional replacement baseline; PDF publication pending upload.

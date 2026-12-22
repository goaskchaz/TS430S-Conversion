# Phase 1 Commercial Module Evaluation Catalog
TS430S-P1-CMEC-001 | Revision 0.1 | 2026-12-22
All candidates provisional; no purchase or electrical validation recorded.

| ID | Candidate | Purpose | Status |
|---|---|---|---|
| C01 | Arduino Mega 2560 | MCU, EEPROM, GPIO, encoder, diagnostics | Existing prototype platform |
| C02 | DFRobot DFR0921 | Terminal shield / candidate IDB and power conversion | Preferred for evaluation |
| C03 | MCP23017 or MCP23S17 module | Additional GPIO | Optional |
| C04 | Suitable logic buffer / translator | Legacy interface | Select after measurements |
| C05 | Filtered buck regulator and optional 3.3 V regulator | Separate power branch if shield inadequate | Optional |
| C06 | Radio-specific display/interface adapter | Display, PLL, termination and hardware TX inhibit | Design after ICD |

Evaluation: verify manufacturer schematic, supply range and rail current, pin mapping, timing, voltage compatibility, reset states, RF noise, mechanical fit, availability and cost. Use onboard MCU functions before adding modules. Keep original audio/RF/IF/PA paths outside IDB. No generic module is assumed compatible with original radio.

Planning estimate: approximately $100–120 for prototype parts excluding existing Mega, donor, instruments, shipping and unforeseen adapters; not a current quotation.

# REF-001 — Kenwood TS-430S Service Manual
Trio-Kenwood Corporation, 1983. Uploaded scan: ts430s-service-manual.pdf, 56 pages, 23,090,553 bytes. Primary reference for all four phases. Binary upload pending; the available text-file interface cannot transfer the original PDF. Reference copy online: https://www.qsl.net/sp9hzx/img/servmants430.pdf (not verified identical to uploaded scan).

## Page index
2 specifications; 3–9 circuit descriptions; 9–15 semiconductor data; 16–23 parts lists; 24 switch unit; 25 encoder and display; 26–27 RF; 28–29 IF; 30–31 PLL; 32–33 control; 34 final and filter; 35–38 disassembly; 39–49 adjustments; 50 level diagram; 51 block diagram; 52–56 accessories.

## Engineering overview
The original receiver uses double conversion at 48.055 MHz and 8.830 MHz for SSB/CW/AM; FM adds a 455 kHz conversion (p.3). PLL architecture and protection circuits are described on pp.6–7. Digital control uses NEC µPD8049C-279, µPD8243C expanders, TC4512BP selectors and battery-backed RAM (pp.7–9). Figure 4 and tables 8–10 document processor and expander signals, including display digits/segments, band data, PLL data and clock, encoder and control inputs. The control board also contains oscillator circuitry: do not assume wholesale removal is safe. Display board uses FTP907 (p.25); verify drive voltages and timing. Original encoder adjustment is on p.42. Microprocessor operation checks on pp.46–47 are the initial Phase 1 functional acceptance test basis: reset, band, dial, memory, scan, A/B, microphone UP/DOWN and lock.

## Phase applications
P1: map HMI and control interfaces, preserve analog/oscillator functions, reproduce original behavior. P2: use RF/IF/PLL schematics and adjustment procedures to establish baseline and evaluate upgrades. P3: compare proposed features against existing capabilities and control mappings. P4: use system block diagram and mechanical drawings to assess reuse of enclosure, controls, filtering and protection.
## Next actions
Create board inventory, interface control document, original control function matrix and baseline test plan. Verify donor revision, connector pinouts, electrical levels and timing against actual hardware. No hardware validation has been performed.

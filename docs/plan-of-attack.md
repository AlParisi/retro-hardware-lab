# Plan of attack

## Goal

Develop a modular analog synth voice from individually documented, reproducible modules, then expand into digital/FPGA/ASIC work.

## Phase 0 — Set up the lab

- Create the GitHub repository and push this starter structure.
- Install KiCad and LTspice or ngspice.
- Establish a consistent project template.
- Choose a safe, low-voltage bench supply and measurement approach.
- Create a component inventory and datasheet archive (store links, not copyrighted PDFs unless permitted).

## Phase 1 — Define interfaces before circuits

Use Eurorack-style conventions as a starting point, but document our own choices before final PCB design.

Provisional interface targets (to be validated):
- Power: +12 V / -12 V, with local decoupling; optional +5 V only if needed.
- Audio: nominally 10 Vpp modular signal; design headroom and clipping behavior explicitly.
- CV: define pitch CV standard and polarity; use 1 V/octave for VCO.
- Gate: define low/high thresholds and allowable voltage range.
- Panel: consistent jack, potentiometer and switch footprints.
- Protection: input resistors, clamp/protection strategy, reverse-power protection where appropriate.

Do not finalize these values until the selected designs and intended interoperability are reviewed.

## Phase 2 — Build modules in this order

### 1. Mixer
Start with a simple unity/inverting summing mixer. It teaches op-amp behavior, input impedance, gain, headroom and clipping. Add attenuators later.

### 2. VCO
Build a documented oscillator with:
- stable core
- 1 V/octave input
- coarse/fine tuning
- waveform outputs (start with triangle/square; add saw/sine shaping later)
- frequency range and tracking measurements

### 3. VCF
Choose one topology intentionally:
- OTA-based (e.g. LM13700): educational and modular-friendly
- transistor ladder: classic character, more tuning and matching
- state-variable: multiple simultaneous outputs and approachable analysis

Start with one topology, not several at once.

### 4. VCA
Build a linear or exponential control VCA. For the first voice, prioritize predictable CV response, low control feedthrough and useful gain range.

### 5. ADSR
Use a gate-triggered envelope with attack, decay, sustain and release controls. Verify behavior for short gates, legato/retrigger and gate held high.

### 6. Integrate a voice
Patch:
VCO → Mixer → VCF → VCA → Output
ADSR → VCA CV
Optional ADSR → VCF CV

Test levels, noise, clipping, pitch tracking and control ranges.

## Phase 3 — Design and release each module

Each module should include:
- `README.md`: purpose, specs, source, operating notes
- `schematic/`: native editable schematic and PDF export
- `simulation/`: netlist/model, plots and assumptions
- `hardware/`: PCB source, manufacturing outputs when ready
- `BOM.csv`: reference, value, package, manufacturer part, alternatives, quantity
- `tests/`: measurement checklist and results
- `CHANGELOG.md`: revisions and known issues

## Phase 4 — PCB and fabrication

1. Prototype on breadboard or perfboard where appropriate.
2. Measure against written acceptance criteria.
3. Review footprint and connector orientation.
4. Run ERC/DRC.
5. Generate Gerbers and drill files.
6. Check BOM availability and substitutions.
7. Order a small prototype run.
8. Record assembly and test results.

## Phase 5 — Expand

After the analog voice works:
- add buffered multiples, attenuators and attenuverters
- add LFO and clock/divider
- build a digital sequencer or MIDI-to-CV
- move selected digital blocks to FPGA
- explore ASIC with a small audio/control peripheral

## Definition of done

A module is considered complete only when it has:
- documented circuit source and design rationale
- editable schematic and PCB
- BOM with sourcing alternatives
- verified power and interface limits
- simulation where appropriate
- measured prototype results
- assembly and calibration instructions
- known limitations and revision history

# retro-hardware-lab

A documented electronics lab for retro-computing, retro-console hardware, modular analog synthesis, FPGA and eventually ASIC design.

## Current focus: analog modular synth

The first milestone is a small, interoperable analog voice built from individual modules:

`VCO → Mixer → VCF → VCA → Output`

An `ADSR` envelope controls the VCA. Later, the ADSR can also modulate the VCF cutoff.

## Repository map

- `docs/` — study notes, architecture, design decisions and lab practices
- `sources/` — curated links to books, courses, videos, blogs, forums, magazines and reference documentation
- `analog/` — analog synth modules; each project gets schematic, BOM, PCB, simulation and test records
- `digital/` — TTL/CMOS logic, bus interfaces and discrete digital systems
- `fpga/` — HDL modules, testbenches and FPGA implementations
- `asic/` — RTL-to-GDS experiments and tapeout candidates
- `retro/` — computer and console architecture notes / implementations
- `pcb/` — reusable board templates, manufacturing notes and footprints
- `tools/` — scripts, calculators and project utilities

## Working principles

1. Preserve and cite the source project when adapting a circuit.
2. Keep original design files editable (KiCad, LTspice/ngspice, HDL).
3. Record all component values, package/footprint, substitutions and revisions.
4. Simulate where useful, then prototype, measure and document.
5. Never treat a simulation as proof of hardware performance.
6. Include supply rails, current draw, calibration and test procedures.
7. Respect source licenses; distinguish reference designs from original work.

## First milestone

Build and document the five basic synth modules:

1. VCO
2. VCF
3. Mixer
4. VCA
5. ADSR

See [`analog/README.md`](analog/README.md) and [`docs/plan-of-attack.md`](docs/plan-of-attack.md).

## Project status

Planning and source collection. No circuit is yet approved for fabrication.

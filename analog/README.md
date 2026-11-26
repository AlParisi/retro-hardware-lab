# Analog synth modules

First hardware milestone: a modular analog synth voice.

## Signal flow

VCO → Mixer → VCF → VCA → Output
ADSR → VCA CV
Optional ADSR → VCF cutoff CV

## Module order

1. Mixer — easiest first build; validates audio levels and op-amp supply.
2. VCO — core oscillator, 1 V/octave tracking, tuning and waveform outputs.
3. VCF — select one topology after reviewing designs.
4. VCA — amplitude control with defined CV response.
5. ADSR — gate-triggered envelope and retrigger behavior.
6. Integration — patch and measure the complete voice.

## Each module must contain

- README and design requirements
- source links and attribution
- editable schematic
- simulation files and assumptions
- BOM with manufacturer part numbers and alternatives
- PCB source and footprint notes
- test/calibration procedure
- measurements and revision history

No module is considered production-ready until its supply, signal/CV ranges and measured performance are documented.

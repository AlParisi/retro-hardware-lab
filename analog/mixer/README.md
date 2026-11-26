# Mixer — project brief

## Goal
Build the first audio module: a simple multi-input summing mixer.

## Initial topology
An op-amp inverting summing amplifier is a good starting point. Each input has a series resistor; feedback resistor sets gain. Add input attenuators and output level control after the basic circuit is measured.

## Requirements to decide
- Number of inputs (start with 3 or 4)
- Unity gain per input or adjustable gain
- Input impedance
- Maximum unclipped input/output
- Power rails and current budget
- Panel width and jack/pot layout

## Work sequence
1. Compare 2–3 documented mixer designs.
2. Select a topology and record why.
3. Simulate clipping/headroom and resistor values.
4. Prototype on breadboard.
5. Measure gain, noise, clipping and channel interaction.
6. Design PCB in KiCad.
7. Review ERC/DRC and BOM.
8. Build and document revision A.

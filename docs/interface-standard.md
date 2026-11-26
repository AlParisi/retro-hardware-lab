# Module interface standard (draft)

This document is intentionally provisional. Confirm standards before committing to panel/PCB designs.

## Power
Candidate rails: ±12 V Eurorack-style supply. Define connector pinout, current budget, reverse-polarity protection and decoupling before first PCB.

## Audio
Use a consistent nominal signal level and document maximum unclipped input/output. Avoid assuming all external equipment uses the same level.

## CV
- Pitch: target 1 V/octave for VCO.
- Modulation CV: document range, polarity and input scaling per jack.
- Attenuators/attenuverters should have consistent panel behavior.

## Gate and trigger
Define low/high voltage thresholds, minimum pulse width, input protection and retrigger behavior.

## Mechanical
Choose one panel width grid, jack type, pot footprint, mounting-hole pattern and PCB depth convention.

## Revision policy
Any change to power, connector pinout, CV scale or signal-level convention requires a compatibility note.

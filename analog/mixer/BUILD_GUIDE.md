# Mixer build guide — lab procedure

This is a practical lab plan based on the mki x es.EDU Mixer manual. It is not a substitute for the original schematic, datasheets or safe bench practice.

## 0. Before buying parts

- Download/read the original manual from the source link in `../../sources/moritz-klein-mixer.md`.
- Identify the exact revision of the schematic/PCB you intend to reproduce.
- Check every reference designator and value against the schematic. The BOM CSV is a transcription of the manual's kit list, not a fully validated purchasing BOM.
- Select exact jack, potentiometer, power-header and PCB footprints before ordering mechanical parts.
- Check local availability and datasheets; do not assume two visually similar jacks have the same switched-contact pinout.

## 1. Bench setup

Required:
- Current-limited dual bench supply or the existing ±12 V PSU with a suitable current limit/fuse.
- Digital multimeter.
- Oscilloscope (two channels useful) and function generator, or a known audio source.
- Breadboard, jumpers, audio cables and a known-good amplifier/interface.
- Soldering station, ventilation/fume extraction, tweezers and magnification.

Keep the +5 V rail disconnected. Connect circuit 0 V to PSU 0 V and instrument ground. Never connect/disconnect the module while powered.

## 2. Understand the circuit before wiring

Study the manual sections in order:
1. passive mixing and why source impedances interact;
2. op-amp buffer and inverting amplifier behavior;
3. three-channel summing stage;
4. polarity recovery / output stage;
5. diode clipping and CLP gain stage;
6. final schematic and module assembly appendix.

Use the original schematic as the wiring authority. Pay particular attention to TL072 pin 4 (V−) and pin 8 (V+), and verify the selected manufacturer's datasheet before applying power.

## 3. Prototype in stages

### Stage A — power and op-amp sanity

- Build the ±12 V rails and common ground on breadboard.
- Verify +12 V, 0 V and −12 V with a meter before inserting ICs.
- Add local 100 nF decoupling close to each IC supply pair; fit electrolytics with correct polarity.
- Insert TL072 into a socket only after confirming notch/pin 1 orientation.
- Power up with current limit conservative; stop immediately if current rises unexpectedly or any component heats.

### Stage B — clean mixer path

- Build only the three input attenuators and clean summing/output stages from the original schematic.
- Start with one channel, then two, then all three.
- Apply a low-amplitude sine wave (e.g. 100 mVpp at 1 kHz) to one input and terminate unused inputs consistently.
- Observe output amplitude and polarity at MIX and INV.
- Repeat on each channel; check that each level pot moves smoothly from minimum to maximum.
- Combine two signals at different frequencies and verify that both appear at the output.
- Increase amplitude gradually while watching for clipping; do not begin with maximum modular levels.

### Stage C — clipping path

- Add the two 1N4148 diodes in the exact orientation shown in the schematic.
- Install the 20 kΩ trimmer at its specified setting / safe initial position from the manual.
- Verify CLP separately from MIX and INV.
- Adjust the trimmer slowly while monitoring waveform symmetry, clipping threshold and output amplitude.
- Do not infer the trimmer's safe end-stop from appearance; confirm the wiper/end-terminal wiring in the schematic.

## 4. Assembly of a through-hole PCB

If making a PCB based on the documented design:
1. Inspect bare PCB for shorts, damaged pads and incorrect footprint assumptions.
2. Solder lowest-profile parts first: resistors, diodes, IC sockets, small capacitors, then electrolytics and headers.
3. Observe diode bands, electrolytic polarity and IC socket orientation.
4. Fit panel-mounted pots and jacks loosely; mount the panel and align all hardware before final soldering.
5. Check every solder joint under magnification; remove bridges and flux residue as appropriate.
6. With ICs removed, check resistance between +12 V/0 V/−12 V and check for obvious shorts.
7. Power with current limit; verify rail voltages at the IC pins before inserting ICs.
8. Insert ICs with power off, observing notch/pin 1.

Do not fabricate from a hand-redrawn schematic until ERC/DRC, footprint checks and a second-person review are complete.

## 5. Initial calibration and verification

- Set the trimmer per the manual's calibration procedure; document starting and final positions.
- Verify all three input channels individually and in combination.
- Verify MIX and INV polarity and gain.
- Verify CLP clipping behavior and that the clean outputs remain unaffected.
- Check for oscillation, DC offset, hum, audible hiss and channel bleed.
- Record supply current on both rails after warm-up.

## 6. Safety and troubleshooting

- Power off before continuity checks, soldering or moving jumpers.
- Never short an op-amp output to a supply rail.
- If an IC heats, power off immediately; inspect orientation, pinout and rail polarity.
- If output is stuck near a rail, check feedback paths, op-amp supply pins and summing-node wiring.
- If only one channel fails, inspect that pot, jack normal contacts and its summing resistor.
- If CLP alone fails, inspect diode orientation, trimmer wiring and third op-amp feedback network.
- Keep audio signal ground and PSU 0 V common; avoid creating multiple unintended ground paths.

## 7. Documentation to capture

Record:
- PCB/schematic revision and source;
- exact component manufacturer/part numbers and substitutions;
- PSU rail voltages and current draw;
- input amplitude/frequency and measured output amplitude;
- gain per channel, output polarity and clipping threshold;
- trimmer setting;
- photos of both PCB sides and panel;
- faults, fixes and next revision.

No measured values should be entered as results until measured on the actual prototype.

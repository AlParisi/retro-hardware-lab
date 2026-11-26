# Mixer — test plan

**Status:** acceptance criteria draft; no hardware measurements recorded yet.

## Equipment

DMM, oscilloscope, sine generator/audio interface, current-limited ±12 V supply and known-good monitor/amplifier.

## Power checks

| Test | Procedure | Acceptance |
|---|---|---|
| Rail polarity | Measure at IC power pins before inserting ICs | Correct +12 V / 0 V / −12 V |
| Rail stability | Power with no signal; monitor rails and current | No unexpected current rise, heating or rail collapse |
| Decoupling | Inspect placement and polarity | 100 nF close to ICs; electrolytics correctly polarized |

## Signal checks

| Test | Procedure | Acceptance |
|---|---|---|
| Channel 1/2/3 | Inject low-level 1 kHz sine, other inputs grounded/terminated | Each channel reaches output and level control is smooth |
| Summation | Inject two distinct sine frequencies | Both components visible at MIX |
| MIX polarity | Compare input and output on scope | Match polarity per original schematic |
| INV polarity | Compare input and INV output | Opposite polarity relative to MIX |
| Channel interaction | Change one level pot while observing other channel | No abnormal interaction beyond expected summing behavior |
| Headroom | Increase input amplitude gradually | Clipping onset recorded; no unexpected oscillation |
| CLP | Observe output while adjusting trimmer | Controlled, repeatable diode clipping |
| DC offset | Measure output with no input | Record; investigate unexpectedly large offset |
| Noise/hum | No input, monitor output | Record noise floor and mains-related hum |
| Channel bleed | Drive one channel, monitor others | No abnormal cross-coupling |

## Results log

| Date | Revision | Test | Setup | Measured result | Pass/fail | Notes |
|---|---|---|---|---|---|---|
| — | — | Not yet tested | — | — | — | No prototype measurements yet |

## Release gate

Do not mark revision A ready for fabrication until:
- schematic values and pinouts are cross-checked against source and datasheets;
- BOM has exact footprints and purchasable part numbers;
- prototype passes power and signal tests;
- KiCad ERC/DRC are clean or documented exceptions are reviewed;
- mechanical panel/jack/pot alignment has been checked.

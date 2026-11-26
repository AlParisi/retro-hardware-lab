# Moritz Klein — mki x es.EDU Mixer

Checked: 2026-11-26.

## Primary sources

- **Build video — Designing a 3-channel mixer with diode distortion from scratch**  
  https://www.youtube.com/watch?v=q8tmUgaXrEQ  
  Introductory design walkthrough for the three-channel mixer with diode-based distortion. The video description lists a starter parts list and links to a CircuitJS simulation.

- **MIXER_MANUAL.pdf — mki x es.EDU Mixer**  
  https://www.bhphotovideo.com/lit_files/1001197.pdf  
  48-page educational manual. Includes circuit schematic, kit bill of materials, passive and active mixer theory, op-amp stages, diode clipping, component notes, tools, module assembly and soldering. This is the main build reference.

- **Definitive Mixer build guide — Patreon post**  
  https://www.patreon.com/moritzklein/posts/definitive-mixer-67974578  
  Original author's post dated 2022-06-19. The post/attachment may require Patreon membership; use the freely accessible manual above where possible.

- **Erica Synths mki x es.EDU overview**  
  https://www.ericasynths.lv/news/post/mki-x-esedu/  
  Background on the educational kit series developed by Erica Synths and Moritz Klein.

## Secondary build notes

- **Eurorack Modular Synth — Mike Thomas**  
  https://www.mikethomas.info/projects/eurorack-modular-synth  
  Independent build notes and parts inventory for the mki x es.EDU mixer. Treat as a cross-check, not the authoritative schematic/BOM.

- **Building a Synthesizer, Chapter 7: Building the Mixer — Craig Stuntz**  
  https://www.craigstuntz.com/posts/2023-09-21-building-a-synthesizer-7.html  
  Independent discussion of the mixer and op-amp concepts.

## What the original manual documents

- Three input channels with B100K level pots.
- TL072 dual op-amps.
- MIX and INV outputs from the clean mixer path.
- Separate CLP path using two 1N4148 diodes and a 20 kΩ trimmer.
- Manual BOM: 100 kΩ ×8, 27 kΩ ×1, 1 kΩ ×3, 10 Ω ×2; 47 µF ×2, 100 nF ×6; SB140 Schottky ×2, 1N4148 ×2; B100K pots ×3, 20 kΩ trimmer ×1; six switched mono jacks; TL072 ×2.

The manual notes that SB140 may be substituted by a suitable 1N5818 variant. Check datasheets and physical package before substitution.

## Reproducibility / licensing notes

The manual and video are copyrighted works by their respective creators. This repository stores bibliographic links, our own notes and independently generated measurement/design files. It does not redistribute the manual or claim the original design/PCB is public domain or open hardware. Before publishing a derivative schematic, PCB, panel or kit, check the current license/permission terms with the rights holder.

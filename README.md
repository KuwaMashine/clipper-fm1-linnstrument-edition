# Clipper FM-1 LinnStrument Edition

A community edition of Clipper 1.3.1 for the M-VAVE FM-1, refined on a LinnStrument over five-pin MIDI. FX5 keeps the first strike’s velocity through a legato phrase. It also includes the gentler vertical slide, progressive hard-strike accent and the shorter-preset release changes from FX4.

## Install FX5

Back up your FM-1’s whole flash in M-Flasher, then install the ready-to-flash package. This exact file was played and recorded on an FM-1 with a UC25HQ80 flash chip and stock bootloader. [Download FX5 (.fwsc)](https://github.com/KuwaMashine/clipper-fm1-linnstrument-edition/releases/download/v1.3.1-fx5/clipper-fm1-linnstrument-fx5.fwsc) · [Installation and rollback](docs/install-fx5.md) · [FX5 release and source](https://github.com/KuwaMashine/clipper-fm1-linnstrument-edition/releases/tag/v1.3.1-fx5)

## Hear TAURUS before and after

Hold a soft low C, add a hard octave, then lift the upper finger. Listen to the last part while the low C is still held. On FX4 it returns louder. On FX5 it returns at the first strike’s level. Lifting both fingers lets the next phrase start with its own velocity. Pitch, pressure and CC74 follow the active pad when you return to it.

The first phrase is **FX4** and the second is **FX5**. Both are stereo USB recordings of the same FM-1 playing the same programmed gesture at the recorded gain. The difference in the returning TAURUS note between hard and soft upper strikes went from +11.78 dB to −0.02 dB. The physical LinnStrument check used five-pin DIN. [Play TAURUS](https://kuwamashine.github.io/clipper-fm1-linnstrument-edition/#taurus) · [Download WAV](https://github.com/KuwaMashine/clipper-fm1-linnstrument-edition/releases/download/v1.3.1-fx5/TAURUS-FX4-then-FX5.wav) · [Hardware and preset tests](docs/fx5-hardware-tests.md)

## Hear RUBBER before and after

[Play the 3-second comparison](https://kuwamashine.github.io/clipper-fm1-linnstrument-edition/#rubber) · [Download the stereo WAV](https://raw.githubusercontent.com/KuwaMashine/clipper-fm1-linnstrument-edition/main/demo/rubber-fx2-fx4.wav)

Listen to the end of each low note. **First is FX2**, the earlier local build with the factory release. **Second is FX4**, with the mixer repair and longer release. Both are direct USB recordings of the same FM-1 playing MIDI note 40 at velocity 123 and CC74 at 110. The takes retain their recorded levels. The second note is about 1.5 dB louder during sustain.

## LinnStrument over DIN

Connect LinnStrument **MIDI OUT** to the FM-1’s **3.5 mm MIDI IN** with a five-pin DIN cable and a **TRS MIDI Type A** adaptor. Power the LinnStrument separately. [FM-1 ports](https://www.tinyloops.com/doc/m-vave_fm1/)

| On the LinnStrument | Setting |
| --- | --- |
| Global Settings → MIDI I/O | Select **MIDI Jacks**. USB can still supply power. |
| Per-Split Settings → MIDI Mode | Select the **left split** and hold **ChPerNote** for about a second. Its light turns light blue. |
| MIDI channels | The left-split shortcut sets **Main 1** and **per-note 2–8**. |
| Bend Range, column 7 · Pitch/X, column 8 | The shortcut sets **±48 semitones**. Enable **Pitch/X → On** for slides and bends. |
| Timbre/Y, column 9 | Enable **On**, select **CC74** and turn **Relative** on. Hold **Relative** to check that its initial value is **64**. Each finger starts centred wherever it lands. |
| Loudness/Z | Enable **On** and select **Chan Pres** (channel pressure). |
| Global Settings → Velocity Sens | **Medium** is a starting point. **High** suits a lighter touch and **Low** a heavier touch. **Fixed** gives every strike the same velocity. |

For a single playing surface, use the left split across the board with Split off. The channel, CC74, pressure and bend assignments come from the ChPerNote shortcut. Set Relative after using that shortcut. [Roger Linn Design’s panel guide](https://www.rogerlinndesign.com/support/linnstrument-support-panel-settings)

**On the FM-1**, hold **HOME**, turn **SELECT** to **MIDI**, then use **knob 2** to set **MPE (CH 2–16)** to **48 ST**. Press **OCT−** to exit. Track level **92** gives 6 dB of headroom compared with 104 and carries across factory sounds on that track. It’s a playing setting you can choose on your own FM-1.

Try **ANALOG → TAURUS** with soft, medium and firm strikes. Land at the front and back of one pad, then deliberately slide up the pad. To check per-note pitch, choose **HYBRID → POLY PAD**, hold two notes and bend just one sideways.

## What changed in FX4

- **MPE feel.** Per-note CC74 uses 35% of Clipper’s slide depth. The MPE filter accent increases across velocities 96–127. The original note-on velocity still reaches the synth. At fixed velocity on TAURUS, two slide values changed attack level by 33.2 dB before tuning and 6.6 dB afterward.
- **Release click.** The track filter carries its rounding error forward. When a part goes idle, the mixer fades its residual output and effects sends over 5.8 ms. RUBBER produced an isolated end spike on eight of nine controlled strikes on FX2 and zero of the same nine on FX4.
- **Factory sounds.** SQR ACID sounded clean in the listening comparison with its release set to 50, about 38 ms. This became the factory default on 165 of 407 sounds, including RUBBER and TAURUS. The remaining 242 retain their release values. You can still edit release per patch. All 407 defaults were checked in software and ten randomly selected presets were replayed on the physical unit.

## Build and credits

The ready-to-flash package and its matching source are attached to the FX5 release. The public build uses Stallion’s redrawn parameter icons and carries its on-device credit. [FX5 release](https://github.com/KuwaMashine/clipper-fm1-linnstrument-edition/releases/tag/v1.3.1-fx5) · [Build instructions](BUILDING.md) · [Upstream manual](README-upstream.md) · [Licensing and asset notices](LICENSING.md)

**Clipper** is by 3dSam (isod89). It grew out of SLOOP and builds on Felucca by Leo Kuroshita / Hügelton Instruments. **Stallion** contributed the parameter icons and the track-filter rounding correction. Copyright (C) 2026 Eberon Limited (John Gorman). The short mixer fade, LinnStrument tuning and factory-release changes are part of this fork. [Clipper](https://github.com/isod89/clipper-fm1) · [Stallion 1.1](https://github.com/EberonLtd/stallion-fm1/releases/tag/v1.1) · [Upstream note-release discussion](https://github.com/isod89/clipper-fm1/issues/44)

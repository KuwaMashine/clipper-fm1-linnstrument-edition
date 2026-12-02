# FX5 hardware and preset tests

On 2 December 2026 we tested the GitHub FX4 download and the FX5 release image on one M-VAVE FM-1 with UC25HQ80 flash and the stock bootloader. The firmware SHA-256 for FX5 is `889a4c52230474126d7fa9161e3b5e860d82a5d390cfcf42c811a517705499a3`. Audio was captured directly from the instrument over stereo USB at 44.1 kHz.

## Holding a low note and playing the octave

The FM-1 received low C (MIDI 48, velocity 48) on member channel 2. Before releasing it we added the octave (MIDI 60) on channel 3 at either velocity 40 or 122. We lifted the octave, measured the low note while it was still held and compared the two upper-strike conditions.

| Preset | FX4, hard minus soft upper strike | FX5, hard minus soft upper strike |
| --- | ---: | ---: |
| ANALOG → TAURUS | +11.78 dB | −0.02 dB |
| ACID → RUBBER | +12.69 dB | −0.05 dB |

FX4 used one pair per patch. FX5 used the medians of four soft and four hard octaves per patch. An earlier RUBBER take dropped out on return. All eight returns sounded in the repeat. On both patches a fresh hard strike was more than 8 dB louder than a fresh soft strike. The TAURUS comparison plays the soft-low, hard-octave gesture on FX4 and then FX5. It retains the recorded levels and has a short gap between takes. [Play TAURUS](https://kuwamashine.github.io/clipper-fm1-linnstrument-edition/#taurus) · [Stereo WAV](https://github.com/KuwaMashine/clipper-fm1-linnstrument-edition/releases/download/v1.3.1-fx5/TAURUS-FX4-then-FX5.wav)

A separate test exercised the overlap in software on all **117** factory presets that select LEGATO, out of 407 inspected. On the LinnStrument over five-pin DIN, the player confirmed TAURUS held its level in both strike orders and RUBBER returned steadily and ended cleanly on the monitor.

## RUBBER at note-off

The isolated end spike occurred on **8 of 9** controlled strikes on the earlier FX2 build, **0 of 9** on FX4 and **0 of 9** on FX5. In the three-second before/after, both takes use note 40, velocity 123, CC74 at 110. The FX4 sustain is about 1.5 dB louder. The audible feature to compare is the end of each note. FX2 already includes the Stallion-style filter correction. FX4 also fades the residual track and effects sends over 5.8 ms when the track goes idle and lengthens the factory release on RUBBER to about 38 ms. [Play RUBBER before and after](https://kuwamashine.github.io/clipper-fm1-linnstrument-edition/#rubber) · [RUBBER, played over DIN on FX5](https://github.com/KuwaMashine/clipper-fm1-linnstrument-edition/releases/download/v1.3.1-fx5/RUBBER-FX5-LinnStrument-DIN.wav)

The 46-second DIN recording is straight from the FM-1’s USB audio output. There are a few short notes at the beginning and a longer played passage from about 27 seconds. The computer sent no performance MIDI during that take.

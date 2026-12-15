# LM386 Stereo Bridge Audio Amplifier

A stereo audio amplifier that takes a laptop's line-level signal (about 15 mV) and drives two 4 Ω speakers, designed for up to 2 W per channel from a 9 V supply. I designed it in KiCad, laid out and routed the PCB, soldered it, and tested it. 

<!-- Add a photo of the finished board here: ![Finished board](board.jpg) -->

## Why a bridge amplifier?

To get 2 W into a 4 Ω speaker:

| Quantity | Value |
| --- | --- |
| V<sub>rms</sub> = √(P × R) = √(2 W × 4 Ω) | 2.83 V |
| V<sub>peak</sub> = 1.414 × V<sub>rms</sub> | 4.0 V |
| V<sub>peak-to-peak</sub> | 8.0 V |

A single LM386 can't swing 8 V peak-to-peak from a 9 V supply. In a **bridge configuration**, two amplifiers drive opposite ends of the speaker in opposite phase, which doubles the voltage across it. This design uses **three LM386s**: the left speaker sits between outputs 1 and 2, and the right speaker between outputs 2 and 3, so both channels share the middle amplifier.

## Circuit details

- Each LM386 has a bypass capacitor (pin 7), a gain capacitor (pins 1–8), a 470 µF output coupling capacitor, and a Zobel network (10 Ω + 0.047 µF) for stability
- One volume potentiometer per channel
- 9 V input with an on/off switch, 470 µF supply capacitor, and a power LED (1 kΩ series resistor)

## Design process

1. **Schematic capture (KiCad):** placed symbols, connected signal paths with net labels, annotated, and ran the Electrical Rules Check until it reported **0 errors**
2. **Footprints:** DIP-8 for the LM386s, through-hole footprints for resistors and capacitors, and screw terminals for input, speakers, and power
3. **Placement:** stacked the three LM386s vertically with each one's supporting parts next to it to keep traces short; put knobs, switch, LED, and terminals on the board edges
4. **Routing:** routed on the front copper layer, used the back layer and vias for crossings, and added a back-layer ground fill. The Design Rules Check passed with **0 errors and 0 unconnected items**
5. **Soldering:** soldered low-profile parts first, then larger ones. Used IC sockets so the chips went in only after the joints were checked

<!-- Add schematic and PCB screenshots here:
![Schematic](schematic.png)
![PCB layout](pcb.png) -->

## Testing

Tested with a 9 V supply, a function generator as the input, and an oscilloscope.

| Test | Result |
| --- | --- |
| Power LED lights when switched on | Pass |
| Left channel produces sound | Pass |
| Right channel produces sound | Pass |
| Left volume knob controls output | Pass |
| Right volume knob controls output | Pass |
| Output at low/medium/high settings | Pass |

## What I learned

Both channels played sound, but only one channel's waveform matched the LTspice simulation on the oscilloscope. The simulation uses ideal parts, while the real board has component tolerances, noise, and solder imperfections. Tracking down that gap taught me how a simulated design and a physical one can differ, and what to check when they do.

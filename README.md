# Browser-Based Modular Synthesis

**A Practical Manual for the Web Audio API** (v2.0) by José Velázquez, MA

A technical reference for building synthesisers, sequencers and hybrid analogue–digital signal chains in the browser with JavaScript.

**Read it:** [PDF](web-audio-synthesis-manual-v2.pdf) · [Markdown](web-audio-synthesis-manual-v2.md)

## What's inside

- The audio graph, oscillators, filters, envelopes and LFOs
- Noise, custom waveforms and waveshaping
- Sample-accurate sequencing with a lookahead scheduler
- Custom DSP with `AudioWorklet`
- Web MIDI and analogue re-amping
- A complete monophonic synth, and a simple polyphonic voice pool
- PlantUML diagrams (`.puml` sources with rendered `.svg` files)

## Using the code

The examples are written to be copied section by section; some depend on earlier ones. Browsers only start audio after a click or keypress, and `AudioWorklet` and Web MIDI need HTTPS or `localhost`.

Browser support varies. The envelopes, synth and bitcrusher were tested in headless Chromium; Firefox, Safari and real hardware have not been tested.

## Related

- [Audio & MIDI API Projects](https://github.com/josev2046/v-w-web-audio-tools): browser-based instruments and tools
- *Voltage, Sequence & Speech: The Complete Capstone Edition (Vols. 01–03)*, ISBN 9798165763465: the MS-10, SQ-10 and VC-10 hardware workflow

© 2026 José Velázquez, MA · [Voltage & Wave](https://voltageandwave.co.uk/)

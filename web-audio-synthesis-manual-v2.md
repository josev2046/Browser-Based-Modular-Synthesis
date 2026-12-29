# Browser-Based Modular Synthesis: A Practical Manual for the Web Audio API

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25752109.svg)](https://doi.org/10.5281/zenodo.25752109)

**Author:** José Velázquez, MA  
**Studio & Imprint:** Voltage & Wave, London (`https://voltageandwave.co.uk/`)  
**Edition:** Repository Reference Manual (v2.0, December 2026)

A technical reference for building custom software synthesisers, algorithmic sequencers, and hybrid analogue-digital signal chains directly in the web browser using JavaScript and the native Web Audio API. Designed as a digital-side companion to the *Hardware Capabilities Series* of analogue studio manuals.

---

## Table of Contents

1. [The Audio Graph Architecture](#1-the-audio-graph-architecture)
2. [Core Synthesis Building Blocks](#2-core-synthesis-building-blocks)
3. [Envelopes & Parameter Automation (`AudioParam`)](#3-envelopes--parameter-automation-audioparam)
4. [Modulation & Low-Frequency Oscillators (LFOs)](#4-modulation--low-frequency-oscillators-lfos)
5. [Noise, Custom Waveforms & Waveshaping](#5-noise-custom-waveforms--waveshaping)
6. [Sample-Accurate Sequencing & Clocking](#6-sample-accurate-sequencing--clocking)
7. [Custom DSP with `AudioWorklet`](#7-custom-dsp-with-audioworklet)
8. [Hardware Integration: WebMIDI & Analogue Re-Amping](#8-hardware-integration-webmidi--analogue-re-amping)
9. [Complete Monophonic Synthesiser Implementation](#9-complete-monophonic-synthesiser-implementation)
10. [References & Further Reading](#10-references--further-reading)

---

## 1. The Audio Graph Architecture

The Web Audio API operates on a directed graph model inside an `AudioContext`. Conceptually, the `AudioContext` functions as a virtual studio rack, individual `AudioNode` instances act as hardware modules, and the `.connect()` method functions as a patch cable [1].

```text
[ OscillatorNode ] ──▶ [ BiquadFilterNode ] ──▶ [ GainNode ] ──▶ [ AudioDestinationNode ]
      (VCO)                   (VCF)                (VCA)            (Audio Interface Out)
```

### Initialising the Context

Browsers block audio playback until a user interacts with the page (e.g. a click or keystroke) to prevent unwanted autoplay [1]. Always initialise or resume the `AudioContext` inside a user gesture handler [1].

```javascript
let audioCtx;

function initAudio() {
  if (!audioCtx) {
    // Standard constructor; defaults to the hardware sample rate (typically 44.1kHz or 48kHz)
    audioCtx = new AudioContext({ latencyHint: 'interactive' });
  }
  if (audioCtx.state === 'suspended') {
    audioCtx.resume();
  }
}
```

### Key Graph Principles
* **Single-use oscillators:** An `OscillatorNode` can only be started (`start()`) once; after it stops, it cannot be restarted [1]. Once stopped, disconnected from use and no longer referenced, it can be garbage-collected [1]. For polyphonic or re-triggered notes, instantiate a new oscillator per voice/trigger, or keep oscillators running continuously and gate them via a `GainNode` (mirroring true analogue subtractive architecture) [1].
* **Fan-out and fan-in:** One node can connect to multiple destinations (splitting a signal), and multiple nodes can connect to a single destination (summing/mixing signals automatically) [1].

---

## 2. Core Synthesis Building Blocks

Traditional East Coast subtractive synthesis relies on three primary voltage-controlled modules: an oscillator (VCO), a filter (VCF) and an amplifier (VCA).

### Voltage-Controlled Oscillator Equivalent: `OscillatorNode`

Generates periodic waveforms at a specified frequency in Hertz (Hz) [1].

```javascript
const osc = audioCtx.createOscillator();
osc.type = 'sawtooth'; // Standard options: 'sine', 'square', 'sawtooth', 'triangle'
osc.frequency.value = 110; // A2 in Hz
osc.detune.value = 5; // Fine pitch offset in cents (100 cents = 1 semitone)
```

### Voltage-Controlled Filter Equivalent: `BiquadFilterNode`

Shapes the harmonic spectrum of a signal [1].

```javascript
const filter = audioCtx.createBiquadFilter();
filter.type = 'lowpass'; // Options: 'lowpass', 'highpass', 'bandpass', 'notch', 'allpass', 'peaking', 'lowshelf', 'highshelf'
filter.frequency.value = 800; // Cutoff frequency in Hz
filter.Q.value = 8.5; // Resonance. For lowpass/highpass, Q is in decibels; higher values yield acid-style squelch
```

### Voltage-Controlled Amplifier Equivalent: `GainNode`

Scales the amplitude of an incoming signal [1]. A `gain.value` of `0` is silent; `1` is unity gain [1].

```javascript
const vca = audioCtx.createGain();
vca.gain.value = 0.0; // Closed by default until triggered by an envelope
```

---

## 3. Envelopes & Parameter Automation (`AudioParam`)

Parameters like `osc.frequency`, `filter.frequency` and `vca.gain` are not standard JavaScript numbers – they are `AudioParam` objects [1]. Mutating `.value` directly during playback causes audible clicks (zipper noise) due to instantaneous jumps in the parameter’s value [1].

Instead, schedule smooth, sample-accurate transitions against `audioCtx.currentTime` (a high-precision double representing seconds since the context started) [1].

### ADSR Envelope Implementation

These functions use `setTargetAtTime()`, which starts from whatever value the parameter has at the scheduled moment. They therefore work whether a note is played immediately or scheduled in advance. Do not read `param.value` to find a future level: it reports only the present one.

```javascript
// Cancel later automation, holding the level reached at `time`
function holdParam(param, time) {
  if (param.cancelAndHoldAtTime) {
    param.cancelAndHoldAtTime(time);
  } else {
    param.cancelScheduledValues(time); // For browsers without cancelAndHoldAtTime
  }
}

function triggerADSR(param, time, { attack, decay, sustain }, peakLevel = 1.0) {
  holdParam(param, time);

  // Attack: rise towards the peak (about 95% of the way after `attack` seconds)
  param.setTargetAtTime(peakLevel, time, Math.max(attack, 0.003) / 3);

  // Decay: settle towards the sustain level
  param.setTargetAtTime(peakLevel * sustain, time + attack, Math.max(decay, 0.003) / 3);
}

function releaseADSR(param, time, release) {
  holdParam(param, time);
  param.setTargetAtTime(0, time, Math.max(release, 0.003) / 5);
}
```

---

## 4. Modulation & Low-Frequency Oscillators (LFOs)

In hardware modular synthesis, any control voltage (CV) source can modulate any destination. In the Web Audio API, connecting an audio-rate node directly into an `AudioParam` sums the modulation signal with the parameter's base `.value` [1].

### Patching an LFO to Filter Cutoff

```javascript
// 1. Create the LFO (an oscillator running at sub-audio rate)
const lfo = audioCtx.createOscillator();
lfo.type = 'triangle';
lfo.frequency.value = 2.5; // 2.5 Hz modulation rate

// 2. Create an attenuator (GainNode) to control modulation depth in Hz
const lfoDepth = audioCtx.createGain();
lfoDepth.gain.value = 450; // Sweeps the filter cutoff +/- 450 Hz

// 3. Patch: LFO -> Attenuator -> Filter Cutoff AudioParam
filter.frequency.value = 1000; // Centre frequency (sweeps between 550 Hz and 1450 Hz)
lfo.connect(lfoDepth);
lfoDepth.connect(filter.frequency);

lfo.start();
```

This same pattern applies to **FM Synthesis** (connecting an audio-rate oscillator into another oscillator's `.frequency` parameter) and **Vibrato** (connecting an LFO into an oscillator's `.detune` parameter) [1].

---

## 5. Noise, Custom Waveforms & Waveshaping

### White Noise Generation (`AudioBufferSourceNode`)

Essential for percussion synthesis, wind textures or adding analogue-style floor hiss [1].

```javascript
function createNoiseBuffer(ctx, durationSeconds = 2) {
  const bufferSize = Math.floor(ctx.sampleRate * durationSeconds);
  const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
  const data = buffer.getChannelData(0);

  for (let i = 0; i < bufferSize; i++) {
    data[i] = Math.random() * 2 - 1; // White noise between -1.0 and 1.0
  }
  return buffer;
}

const noiseSource = audioCtx.createBufferSource();
noiseSource.buffer = createNoiseBuffer(audioCtx);
noiseSource.loop = true;
```

### Additive & Custom Waveforms (`PeriodicWave`)

Construct custom harmonic spectra using Fourier coefficients (`real` = cosine terms, `imag` = sine terms) [1].

```javascript
// Fundamental + strong 3rd and 5th harmonics (hollow, organ-like timbre)
const real = new Float32Array([0, 0, 0, 0, 0, 0]);
const imag = new Float32Array([0, 1.0, 0, 0.5, 0, 0.25]);

const customWave = audioCtx.createPeriodicWave(real, imag, { disableNormalization: false });
osc.setPeriodicWave(customWave);
```

### Analogue-Style Saturation (`WaveShaperNode`)

Applies a non-linear transfer curve to incoming samples to emulate transistor clipping or tape saturation [1].

```javascript
// Note: peak output is roughly one third of full scale, so add make-up gain if needed
function createSaturationCurve(amount = 50) {
  const samples = 44100;
  const curve = new Float32Array(samples);
  const deg = Math.PI / 180;

  for (let i = 0; i < samples; ++i) {
    const x = (i * 2) / (samples - 1) - 1; // Spans exactly -1 to +1
    curve[i] = ((3 + amount) * x * 20 * deg) / (Math.PI + amount * Math.abs(x));
  }
  return curve;
}

const saturator = audioCtx.createWaveShaper();
saturator.curve = createSaturationCurve(25);
saturator.oversample = '4x'; // Reduces aliasing distortion from harsh harmonics
```

---

## 6. Sample-Accurate Sequencing & Clocking

Standard JavaScript timers (`setInterval` or `setTimeout`) run on the main UI thread and suffer from jitter caused by garbage collection and DOM rendering [1, 2]. For tight rhythmic sequencing, use a **lookahead scheduler**: a lightweight JS timer wakes up every ~25 ms to schedule events slightly ahead of time on the dedicated high-priority audio thread [1, 2].

![Figure 1: Lookahead scheduler sequence](fig1-scheduler-sequence.svg)

*Figure 1: Lookahead scheduler sequence*

```javascript
const tempo = 124; // BPM
const secondsPerSixteenth = (60.0 / tempo) / 4;
const scheduleAheadTime = 0.1; // Look ahead 100 ms
let nextNoteTime = 0.0;
let currentStep = 0;
let timerId = null;
let synth = null;

// Uses the BrowserMonoSynth class from Section 9 (define or import it first)
function getSynth() {
  if (!synth) {
    synth = new BrowserMonoSynth(audioCtx);
    synth.output.connect(audioCtx.destination);
  }
  return synth;
}

function playNoteAtTime(freq, time, duration) {
  getSynth().triggerNote(freq, time, duration);
}

function scheduler() {
  while (nextNoteTime < audioCtx.currentTime + scheduleAheadTime) {
    scheduleStep(currentStep, nextNoteTime);
    nextNoteTime += secondsPerSixteenth;
    currentStep = (currentStep + 1) % 16; // 16-step loop
  }
}

function scheduleStep(stepIndex, time) {
  // 16-step acid/electro bassline pattern in Hz (0 = rest)
  const pattern = [
    110, 0, 110, 130.81,
    0, 146.83, 110, 0,
    164.81, 0, 146.83, 130.81,
    110, 0, 98.0, 0
  ];
  const freq = pattern[stepIndex];
  if (freq > 0) {
    playNoteAtTime(freq, time, secondsPerSixteenth * 0.8);
  }
}

// Start sequencer
function startSequencer() {
  initAudio();
  if (timerId !== null) return; // Avoid stacking timers on repeated clicks
  nextNoteTime = audioCtx.currentTime + 0.05;
  timerId = setInterval(scheduler, 25);
}

// Stop sequencer (notes already scheduled will still play)
function stopSequencer() {
  clearInterval(timerId);
  timerId = null;
  currentStep = 0;
}
```

**Background tabs:** browsers may throttle timers in hidden tabs, to once a second or less often. A 100 ms lookahead cannot bridge that gap, so expect drop-outs, or run the timer in a Web Worker or increase `scheduleAheadTime` while the page is hidden.

---

## 7. Custom DSP with `AudioWorklet`

When built-in nodes are insufficient (e.g. building custom zero-delay feedback filters, granular synthesisers or bitcrushers), `AudioWorklet` lets you write sample-by-sample DSP code that runs directly on the real-time audio rendering thread in blocks of 128 samples [1].

### `bitcrusher-processor.js` (Audio Thread)

```javascript
class BitcrusherProcessor extends AudioWorkletProcessor {
  static get parameterDescriptors() {
    return [
      {
        name: 'bitDepth', automationRate: 'k-rate',
        defaultValue: 8, minValue: 1, maxValue: 16
      },
      {
        name: 'frequencyReduction', automationRate: 'k-rate',
        defaultValue: 0.25, minValue: 0.01, maxValue: 1
      }
    ];
  }

  constructor() {
    super();
    this.phase = 0;
    this.lastSamples = [];
  }

  process(inputs, outputs, parameters) {
    const input = inputs[0];
    const output = outputs[0];
    if (!input || !input[0]) return true;

    const bitDepth = parameters.bitDepth[0];
    const step = Math.pow(0.5, bitDepth - 1); // Quantisation step: 2^bitDepth intervals across -1 to +1
    const freqRed = parameters.frequencyReduction[0];

    for (let i = 0; i < input[0].length; i++) {
      this.phase += freqRed;
      const takeSample = this.phase >= 1.0;
      if (takeSample) this.phase -= 1.0;

      for (let ch = 0; ch < output.length; ch++) {
        if (takeSample && input[ch]) {
          this.lastSamples[ch] = step * Math.round(input[ch][i] / step);
        }
        output[ch][i] = this.lastSamples[ch] || 0;
      }
    }
    return true; // Keep processor alive
  }
}

registerProcessor('bitcrusher-processor', BitcrusherProcessor);
```

### Loading into the Main Graph

Run this inside an `async` function or ES module, with the page served over HTTPS or `localhost`. `osc` must also be started with `osc.start()` before you will hear anything.

```javascript
await audioCtx.audioWorklet.addModule('bitcrusher-processor.js');
const crusherNode = new AudioWorkletNode(audioCtx, 'bitcrusher-processor');
osc.connect(crusherNode).connect(audioCtx.destination);
```

---

## 8. Hardware Integration: WebMIDI & Analogue Re-Amping

### Controlling Browser Synths via WebMIDI

The Web MIDI API allows physical hardware controllers, sequencers or CV-to-MIDI converters to drive browser instruments directly [3]. Browser support varies, and the page must be served from a secure context. The example below plays fixed-length notes, so it ignores velocity and Note Off.

```javascript
async function enableMIDI() {
  if (!navigator.requestMIDIAccess) return;
  const midiAccess = await navigator.requestMIDIAccess();

  const attach = (input) => {
    input.onmidimessage = (message) => {
      const [status, data1, data2] = message.data;
      const command = status & 0xf0;

      if (command === 0x90 && data2 > 0) {
        // Note On: convert MIDI note number to Hz
        const freq = 440 * Math.pow(2, (data1 - 69) / 12);
        playNoteAtTime(freq, audioCtx.currentTime, 0.25);
      } else if (command === 0xb0 && data1 === 74) {
        // Control Change (CC 74 -> Filter Cutoff)
        const cutoff = 50 + (data2 / 127) * 5000;
        getSynth().vcf.frequency.setTargetAtTime(cutoff, audioCtx.currentTime, 0.015);
      }
    };
  };

  midiAccess.inputs.forEach(attach);
  // Also pick up controllers plugged in later
  midiAccess.onstatechange = ({ port }) => {
    if (port.type === 'input' && port.state === 'connected') attach(port);
  };
}
```

This assumes `initAudio()` has run and that `getSynth()` and `playNoteAtTime()` from Section 6 are defined. CC 74 controls the cutoff of the Section 9 synth; each new note's filter envelope overrides it.

### Multi-Channel Routing & Analogue Re-Amping

To route raw browser waveforms out through external 1970s analogue hardware (such as a Korg MS-10’s Korg-35 filter, Korg VC-10 vocoder carrier input, or analogue tape delay) and capture the processed audio back into a DAW or browser [5]:

![Figure 2: Re-amping signal chain](fig2-reamping.svg)

*Figure 2: Re-amping signal chain*

1. **Configure multi-channel output:** By default, `audioCtx.destination` outputs 2 channels (stereo). Where the browser and operating system expose more outputs, set `channelCount` to route independent mono stems to discrete physical outputs [4]. A multi-channel USB audio interface (such as a Focusrite Scarlett 4i4 4th Gen) provides the extra physical outputs.
2. **Gain staging & impedance matching:** Line-level outputs from an audio interface (+4 dBu or -10 dBV) can overdrive vintage 1970s instrument/mic inputs. Attenuate the output `GainNode` (typically `0.15` to `0.35`) or use a dedicated re-amp box before hitting vintage analogue filter inputs.
3. **External audio capture:** Use `navigator.mediaDevices.getUserMedia({ audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false } })` to bring the processed analogue return back into the Web Audio graph via `createMediaStreamSource()`, or capture 24-bit/48kHz WAV stems directly in your DAW, compensating for round-trip latency [4]. *Disabling browser speech-processing flags (`echoCancellation`, `autoGainControl`) is critical to preserve raw frequency response and dynamic range.*

```javascript
// Expand destination to route stems to discrete physical outputs (this example uses Output 3)
// `synthStem` is any mono node, e.g. the GainNode at the end of your synth
if (audioCtx.destination.maxChannelCount >= 4) {
  audioCtx.destination.channelCount = 4;
  audioCtx.destination.channelCountMode = 'explicit';
  audioCtx.destination.channelInterpretation = 'discrete'; // No speaker up/down-mixing

  const merger = audioCtx.createChannelMerger(4);
  synthStem.connect(merger, 0, 2); // Routes the stem to Physical Output 3 only
  merger.connect(audioCtx.destination);
} else {
  console.warn('Fewer than 4 output channels are available to the browser.');
}
```

---

## 9. Complete Monophonic Synthesiser Implementation

A self-contained, single-file class implementing a dual-oscillator subtractive synthesiser with a resonant low-pass filter, dedicated filter/amp envelopes and an LFO.

![Figure 3: Monophonic synthesiser signal flow](fig3-signal-flow.svg)

*Figure 3: Monophonic synthesiser signal flow*

```javascript
class BrowserMonoSynth {
  constructor(audioCtx) {
    this.ctx = audioCtx;

    // Master Output
    this.output = this.ctx.createGain();
    this.output.gain.value = 0.6;

    // VCF (Resonant Low-Pass Filter)
    this.vcf = this.ctx.createBiquadFilter();
    this.vcf.type = 'lowpass';
    this.vcf.frequency.value = 400;
    this.vcf.Q.value = 6.0;

    // LFO -> Filter Cutoff
    this.lfo = this.ctx.createOscillator();
    this.lfo.type = 'sine';
    this.lfo.frequency.value = 1.5;

    this.lfoGain = this.ctx.createGain();
    this.lfoGain.gain.value = 150;

    this.lfo.connect(this.lfoGain);
    this.lfoGain.connect(this.vcf.frequency);
    this.lfo.start();

    // Most recent note; each note has its own VCA
    this.voice = null;

    // Signal Chain: per-note VCA -> VCF -> Master Output
    this.vcf.connect(this.output);
  }

  triggerNote(frequency, startTime = this.ctx.currentTime, duration = 0.3) {
    // Keep very short notes from breaking the envelope order
    duration = Math.max(duration, 0.05);

    // Monophonic: fade the previous note out quickly (call notes in time order)
    if (this.voice) {
      const { amp, oscillators } = this.voice;
      amp.gain.cancelScheduledValues(startTime);
      amp.gain.setTargetAtTime(0, startTime, 0.003);
      oscillators.forEach((osc) => osc.stop(startTime + 0.03));
    }

    // Dual detuned oscillators (Sawtooth + Sub-octave Square)
    const osc1 = this.ctx.createOscillator();
    osc1.type = 'sawtooth';
    osc1.frequency.setValueAtTime(frequency, startTime);

    const osc2 = this.ctx.createOscillator();
    osc2.type = 'square';
    osc2.frequency.setValueAtTime(frequency / 2, startTime); // -1 Octave
    osc2.detune.setValueAtTime(7, startTime);

    const subGain = this.ctx.createGain();
    subGain.gain.value = 0.4;

    // VCA (Amplitude)
    const amp = this.ctx.createGain();
    amp.gain.value = 0;

    osc1.connect(amp);
    osc2.connect(subGain).connect(amp);
    amp.connect(this.vcf);

    // Filter Envelope (Pluck sweep)
    this.vcf.frequency.cancelScheduledValues(startTime);
    this.vcf.frequency.setTargetAtTime(2800, startTime, 0.006);
    this.vcf.frequency.setTargetAtTime(350, startTime + 0.02, duration / 5);

    // Amp Envelope
    amp.gain.setTargetAtTime(0.8, startTime, 0.003);
    amp.gain.setTargetAtTime(0, startTime + 0.01, duration / 6);

    this.voice = { amp, oscillators: [osc1, osc2] };

    // Start & clean up oscillators
    osc1.start(startTime);
    osc2.start(startTime);
    osc1.stop(startTime + duration + 0.05);
    osc2.stop(startTime + duration + 0.05);
  }
}

// --- Usage Example ---
// const ctx = new AudioContext();
// const synth = new BrowserMonoSynth(ctx);
// synth.output.connect(ctx.destination);
// synth.triggerNote(110, ctx.currentTime, 0.5);
```

![Figure 4: BrowserMonoSynth class structure](fig4-class.svg)

*Figure 4: BrowserMonoSynth class structure*

### From Monophonic to Polyphonic

A polyphonic instrument needs one signal chain for each note that sounds at the same time. Rather than building an unlimited number, synthesisers keep a fixed **voice pool**. Each new note takes a free voice; if every voice is busy, it **steals** one, commonly the voice that started longest ago.

The class below pools several `BrowserMonoSynth` instances, so each voice has its own filter, envelopes and LFO. A stolen voice fades out its old note using the monophonic logic above.

```javascript
class SimplePolySynth {
  constructor(audioCtx, voiceCount = 4) {
    this.ctx = audioCtx;
    this.output = audioCtx.createGain();
    this.output.gain.value = 1 / voiceCount; // Leave headroom for chords

    this.voices = Array.from({ length: voiceCount }, () => {
      const synth = new BrowserMonoSynth(audioCtx);
      synth.output.connect(this.output);
      return { synth, startedAt: 0, freeAt: 0 };
    });
  }

  // Call notes in time order
  triggerNote(frequency, startTime = this.ctx.currentTime, duration = 0.3) {
    const oldest = () =>
      this.voices.reduce((a, b) => (a.startedAt <= b.startedAt ? a : b));
    const voice = this.voices.find((v) => v.freeAt <= startTime) || oldest();

    voice.startedAt = startTime;
    voice.freeAt = startTime + Math.max(duration, 0.05) + 0.05;
    voice.synth.triggerNote(frequency, startTime, duration);
  }
}

// --- Usage Example: an A minor chord ---
// const poly = new SimplePolySynth(audioCtx);
// poly.output.connect(audioCtx.destination);
// [220, 261.63, 329.63].forEach((f) =>
//   poly.triggerNote(f, audioCtx.currentTime, 0.8));
```

This design favours clarity over efficiency: every voice's LFO runs even when the voice is silent. It also handles fixed-length notes only; a keyboard instrument would need separate note-on and note-off methods.

---

## 10. References & Further Reading

### Web Standards & Browser Specifications
1. **W3C Audio Working Group.** *Web Audio API* (W3C Recommendation and later drafts). World Wide Web Consortium (W3C). Available at: `https://www.w3.org/TR/webaudio/`
2. **Wilson, Chris.** *"A Tale of Two Clocks — Scheduling Web Audio with Precision"*. HTML5 Rocks / Web.dev Engineering Documentation. Available at: `https://web.dev/articles/audio-scheduling`
3. **W3C Audio Working Group.** *Web MIDI API*, W3C Working Draft, 31 October 2026. World Wide Web Consortium (W3C). Available at: `https://www.w3.org/TR/2026/WD-webmidi-20261031/`
4. **Mozilla Developer Network (MDN).** *Web Audio API Documentation & `AudioWorklet` Architecture Guides*. Mozilla Corporation. Available at: `https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API`

### Analogue Re-Amping & Hardware Workflow Manual (*Hardware Capabilities Series*)
5. **Velázquez, José (MA).** *Voltage, Sequence & Speech: The Complete Capstone Edition (Vols. 01–03)*. London: Voltage & Wave Publications, October 2026. ISBN `9798165763465`.

### Companion Web Tool

6. **Velázquez, José.** *Audio & MIDI API Projects* (experimental browser-based synthesisers, sequencers and MIDI utilities). GitHub repository. Available at: <https://github.com/josev2046/v-w-web-audio-tools> (accessed 29 December 2026).

### Classic Synthesis & DSP Literature
7. **Smith, Julius O. III.** *Physical Audio Signal Processing: For Virtual Musical Instruments and Audio Effects*. Stanford University: Center for Computer Research in Music and Acoustics (CCRMA) / W3K Publishing, 2010.
8. **Zölzer, Udo (Ed.).** *DAFX: Digital Audio Effects* (2nd Edition). Chichester: John Wiley & Sons, 2011. ISBN `9780470665992`.
9. **Strange, Allen.** *Electronic Music: Systems, Techniques, and Controls* (2nd Edition). Dubuque: Wm. C. Brown Company Publishers, 1983. ISBN `9780697036025`.

---

*© 2026 José Velázquez, MA – Voltage & Wave Studio, London.*

# PAULSTRETCH · Deep Time Audio

A single-file, browser-native implementation of the Paulstretch extreme time-stretching algorithm, with a real-time scrubbable playhead and a 3D spectral terrain rendered in WebGL.

Drop in an audio file. The spectrum is smeared across minutes or hours. Walk through the frozen sound.

3D Data Visualization and modified looping and transport controls implemented.

---

## Quick start

1. Open `paulstretch-3d.html` in a modern browser (Chrome, Edge, Firefox, or Safari).
2. Drop an audio file anywhere on the page, or click **Choose audio file**.
3. Press **PLAY**. Drag the terrain to orbit; click it to jump the playhead.

No build step, no server, no dependencies to install. Three.js and the fonts load from CDN, so a network connection is needed on first load. Everything else runs locally — audio never leaves the machine.

**Supported formats:** whatever the browser's `decodeAudioData` accepts — typically WAV, MP3, AAC/M4A, OGG, and FLAC.

**Headphones recommended**, mandatory for the binaural beats module.

---

## How it works

Paulstretch is not a phase vocoder. It does something simpler and stranger:

1. Read a window of `N` samples at the current source position.
2. Apply the Paulstretch window: `(1 − x²)^1.25`.
3. FFT. Keep the magnitude spectrum. **Discard the phase entirely.**
4. Assign each bin a new, uniformly random phase.
5. IFFT, window again, overlap-add at 50%.
6. Advance the source position by `hop / stretch` instead of `hop`.

Throwing away phase is what makes the result smooth rather than granular — there are no transients left to smear, so arbitrarily large stretch factors stay artifact-free. It also means the algorithm is destructive to attack and rhythm by design. This is a texture tool, not a tempo tool.

Because the source position is just a scalar that creeps forward, it can also be dragged, jumped, reversed, or looped at will. That's what makes real-time scrubbing possible here where a rendered offline version would require a re-render.

The spectral FX chain runs on the magnitude spectrum between steps 3 and 4, in the same module order as the original C++ (`ProcessedStretch.cpp`).

---

## Controls

### Transport

| Control | Notes |
|---|---|
| **Stretch** | 1× to 60×, logarithmic |
| **Grain window** | 2048 / 4096 / 8192 / 16384 samples. Larger = smoother and more diffuse; smaller = more grain and detail retained |
| **Pitch** | ±36 semitones, spectral bin remap. Double-click to reset |
| **Volume** | Output gain, pre-soft-clip |
| **Loop xfade** | 0–5 s equal-power crossfade at loop boundaries. A ghost read head continues past the marker while the new position fades in |
| **LOOP / PING-PONG / REVERSE** | Ping-pong implies loop and will enable it |

### Timeline

- Drag anywhere to scrub.
- Drag the **cyan** and **magenta** handles to set loop start and end.
- The loop region is subdivided into 9 numbered sections; keys **1–9** jump to them.
- The clock shows source position, source duration, and the stretched output duration.

### Keyboard

| Key | Action |
|---|---|
| `Space` | Play / hold |
| `←` `→` | Nudge position ±2% |
| `1`–`9` | Jump to loop section |

### 3D terrain

- **Drag** to orbit.
- **Scroll** to zoom.
- **Click** to jump the playhead to that point in time.

The terrain is a static analysis of the whole file: time on X, log-frequency on Z, magnitude on Y. The sweeping grid plane is the current read position, and it pulses with low-band output energy.

---

## Spectrum FX

Ported from Paul Nasca's `ProcessedStretch.cpp`. Each module has its own ON/OFF and processes the magnitude spectrum in the order listed below.

**Harmonics** — a Gaussian comb at integer multiples of a fundamental. GAUSS off gives hard-edged bands instead of smooth ones. Turns anything into a drone at a chosen pitch.

**Freq shift** — linear (not harmonic) frequency shift in Hz. Inharmonic and metallic by nature.

**Octave mixer** — parallel bin-remapped copies at −2, −1, 0, +1, +1.5 (third harmonic), and +2 octaves, summed and normalized.

**Spread** — smooths the spectrum in the log-frequency domain, widening every partial into a band. High values dissolve pitch into noise.

**Filter** — band-pass or band-stop between two edge frequencies, plus a high-frequency damping tilt.

**Free filter** — a drawable EQ curve, −60 to +15 dB across 20 Hz–20 kHz. Click to add a point, drag to move, double-click to remove. Up to 50 points.

**Compress** — spectral RMS leveling. Raises the noise floor and flattens dynamics; useful for making sparse material continuous.

**Stretch env** — the stretch factor as a function of position through the source, ×⅛ to ×8 of the main Stretch setting. Lets one pass hold on some regions and hurry through others.

**Binaural beats** — a Hilbert-transformer frequency shift, half down on the left and half up on the right, producing a beat frequency drawn as an envelope (0.1–30 Hz). Mono blend sets how much the channels are pre-summed. Headphones only; the effect does not survive a loudspeaker.

---

## Signal flow

```
file → decodeAudioData → Float32 channels
   ↓
[ read window at pos ] → window → FFT → magnitude
   ↓
harmonics → freq shift → pitch → octave → spread
   → filter → free filter → compressor
   ↓
random phase → IFFT → window → 50% overlap-add
   ↓
pos += hop / (stretch × stretchEnv)
   ↓
binaural beats (Hilbert, stereo) → tanh soft clip → gain → out
```

---

## Notes and limitations

- Audio runs on `ScriptProcessorNode` at a 2048-sample buffer. It is deprecated but still the most portable path for this kind of block-synchronous work. Under heavy FX load with a 16384 window, dropouts are possible on slower machines — reduce the window size first.
- The whole decoded file is held in memory as Float32. Very long files (over ~20 minutes) will be memory-hungry.
- More than two channels are downmixed to the first two.
- Output is soft-clipped with `tanh`, so pushing volume produces saturation rather than digital clipping.
- Random phase means the output is never bit-identical between passes. This is inherent to the algorithm, not a bug.
- There is no file export. Capture the output with a system audio recorder, or a virtual loopback device, if you need a rendered result.

---

## Credits and licensing

**Algorithm and original software** — Paulstretch (Paul's Extreme Sound Stretch), © 2006–2011 Paul Nasca. <https://hypermammut.sourceforge.net/paulstretch/> · GNU GPL v2.

**Spectral DSP** — pitch and frequency shift, octave mixer, harmonics, spread, filter, compressor, free filter, stretch envelope and binaural beats ported to JavaScript from `ProcessedStretch.cpp`, `BinauralBeats.cpp` and `FreeEdit` by Paul Nasca.

**Hilbert transformer** — allpass filter coefficients by Olli Niemitalo.

**Source consulted** — mirror at <https://github.com/brianloveswords/paulstretch>.

**Libraries and platform** — three.js r128 (MIT) · Web Audio API · WebGL.

**Type** — Syne and JetBrains Mono via Google Fonts (SIL Open Font License).

**JavaScript port, interface and 3D visualization** — built with Claude by Anthropic.

The ported DSP remains under **GNU GPL v2**. Any redistribution of this file, modified or not, must carry the same license and preserve the attribution above.

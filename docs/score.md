# bframes launch score — sound design, mixing and voice (pure Blood)

The launch film's soundtrack is synthesised and mixed entirely by `bframes.audio`
(pure Blood, `std` only): no samples for the music, no DSP library, no python.
Python appears only in `work/score/` as a QA oracle that inspects the finished
WAVs. The narrator voice stems are generated once by an external local TTS model
(owned by the voice work stream) and are placed, ducked and summed by Blood.

```
examples/score/main.blood  --bframes.audio-->  out/launch_score.wav   (instrumental, 46.0 s)
                               + assets/voice/  out/launch_audio.wav    (score + narrator, same length)
```

| file | role |
|---|---|
| `bframes/audio.blood` | synth + extras: reverb, ping-pong delay, pad, bell, boom, crash, heartbeat, whisper, WAV reader, stem mixer, fade / normalise / soft clip |
| `bframes/audio_tests.blood` | 29 tests: the 21 original audio tests + 8 for the extras |
| `examples/score/main.blood` | package `launch_score`, entry `launch_score.main` — the whole composition |
| `work/score/qa.py`, `bands.py`, `busqa.py` | QA oracle (waveform/spectrogram PNG, band share, per-bus dump analysis) |
| `work/score/score_qa.png`, `audio_qa.png` | waveform + RMS + log-frequency spectrogram of both outputs |
| `work/score/REPORT.md` | wave-2 sound report (what was added, numbers, perf, notes) |

## 1. Building and running

Run from the repo root `~/Code/bframes`:

```bash
~/.local/bin/bloodw build -o build/score launch_score.main   # builds the synths + score into build/score
./build/score                                                # renders both WAVs, prints one summary line
./build/score --buses                                        # + per-bus levels, soft-clip ratio, work/score/bus_*.wav
python3 work/score/qa.py out/launch_score.wav work/score/score_qa.png   # numbers + PNG
python3 work/score/qa.py out/launch_audio.wav work/score/audio_qa.png
python3 work/score/bands.py   # octave-ish band balance per act / section
```

**When the voice stems change, just re-run `./build/score`**: the score program
auto-detects `assets/voice/manifest.txt` at run time (no rebuild needed). With no
stems it still writes `out/launch_score.wav` and copies it byte-for-byte to
`out/launch_audio.wav`. Summary line example:

```
launch_score: 46.000 s 48000 Hz stereo | score peak 0.94 rms -15.93 dBFS -> out/launch_score.wav
  | audio peak 0.95 rms -13.44 dBFS | stems mixed: 11 -> out/launch_audio.wav
```

## 2. `bframes.audio` — cinematic extras (public API, additive)

The frozen contract (`Wave`, `Mix`, `mix`, `add_tone*`, `add_sweep`, `add_noise*`,
`add_kick`, `add_hat`, `add_snare`, `add_clap`, `add_impact`, `add_riser`, `midi_hz`,
`add_chord*`, `set_gain`, `peak`, `rms`, `write_wav`) is unchanged. Everything below
is new, documented in the `CINEMATIC EXTRAS` block of `bframes/audio.blood`, and tested
in `bframes/audio_tests.blood`. All functions follow the existing rules: `add_*` clip
to the buffer and SUM, return immediately on NaN / non-finite / non-positive duration,
never trap, and are bit-for-bit deterministic.

```blood
pub struct WavData { pub rate: u64, pub len: u64, pub l: Vec<f64>, pub r: Vec<f64> }

pub fn add_reverb(mut m: Mix, wet: f64, decay: f64)
pub fn add_delay(mut m: Mix, time_s: f64, feedback: f64, wet: f64)
pub fn add_pad(mut m: Mix, start: f64, dur: f64, freqs: [f64], amp: f64, attack: f64, release: f64, detune_cents: f64)
pub fn add_bell(mut m: Mix, start: f64, freq: f64, dur: f64, amp: f64, pan: f64)
pub fn add_boom(mut m: Mix, start: f64, amp: f64)
pub fn add_crash(mut m: Mix, start: f64, amp: f64)
pub fn add_heartbeat(mut m: Mix, start: f64, amp: f64)
pub fn add_whisper(mut m: Mix, start: f64, dur: f64, amp: f64, pan: f64, formant_hz: f64)
pub fn read_wav(path: str) -> WavData needs { std.sys.Fs } fails { std.sys.IoError }
pub fn add_wav(mut m: Mix, wav: WavData, start: f64, gain: f64, pan: f64)
pub fn apply_fade(mut m: Mix, fade_in: f64, fade_out_start: f64, fade_out_end: f64)
pub fn normalize(mut m: Mix, target: f64)
pub fn soft_clip(mut m: Mix, threshold: f64)
```

| function | what it does | bounds / robustness |
|---|---|---|
| `add_reverb` | Schroeder reverb: 8 parallel damped comb filters → 4 series allpasses per channel, all lengths scaled to `m.rate`. `decay` = RT60 in seconds (per-comb feedback `exp(-6.9·D/(rate·RT60))`). Both channels share the comb bank (steady tones get equal L/R gain); the right channel's allpass delays are offset +23 samples (scaled) so L/R are decorrelated but energy-balanced. Send is `0.5*(l+r)`; wet is added on top of dry. | `wet` clamped 0..1, `decay` 0.05..12 s; comb/allpass state soft-saturated (knee 0.95) and final wet soft-saturated at 0.5, so the added peak ≤ `wet` — no runaway, finite. `wet<=0` / `decay<=0` / NaN → no-op. |
| `add_delay` | Ping-pong stereo delay: echo 1 left at `time_s`, echo 2 right at `2·time_s`, … each repeat × `feedback`. Dry untouched, echoes added at `wet`. | `feedback` clamped 0..0.95, `wet` 0..1, `time_s` ≤ 30 s and `< buffer`; delay line soft-saturated (knee 0.9) so echoes stay within ±1 → added peak ≤ `wet`. NaN / `time<=0` / too long → no-op. |
| `add_pad` | 3 detuned voices per note (−detune, 0, +detune cents) panned left/centre/right, each 42 % saw + 58 % triangle with golden-ratio start phases (no coherent onset), cosine attack/release. `amp` is a power-sum budget: each voice gets `amp/√voices` → RMS ≈ 0.4–0.5·amp, peaks ≈ 1.2–2.2·amp (measured 1 note 1.3×, 6-note chord 2×). | freqs ≤ 0 / non-finite / > 0.42·rate skipped; detune clamped 0..100 cents; empty or NaN → no-op; NaN attack/release = 0 s. |
| `add_bell` | Celesta-like inharmonic bell: 5 partials at 1.0, 2.01, 2.76, 3.4, 5.4 × `freq` with per-partial exponential decays (higher partials die faster; 2.01 beats against the fundamental), 3 ms attack, cosine release, tail stops below −80 dB. | peak ≤ `amp`; partials above 0.45·rate skipped (no aliasing, e.g. 5 kHz at 8 kHz rate is silent); `freq<=0`/NaN/dur≤0 → no-op. |
| `add_boom` | Sub drop: 74→27 Hz body (τ 0.70 s, 2.6 s tail), short 185→100 Hz mid thud, two low-passed stereo rumble bursts. | peak ≈ `amp`; non-finite → no-op. |
| `add_crash` | Stereo bright noise crash (~1.25 s decay, L/R different seeds, ±0.5) + short mid burst. | finite; noise crest means peaks up to ~1.5×amp — use amp ≤ 0.3. |
| `add_heartbeat` | Lub-dub: 104→52 Hz thump at `start` (τ 85 ms) + softer 86→46 Hz thump 0.24 s later. | peak ≤ `amp`; silent after start+0.48 s. |
| `add_whisper` | Breathy band-passed noise: Chamberlin state-variable filter around `formant_hz` (slow drift ±22 %, 0.31/0.83 Hz), syllable-like amplitude wobble (1.1 Hz × 0.19 Hz), slow fade in/out. Seed from start+pan → two calls at pan −0.55/+0.55 give a wide stereo bed. | formant clamped 60 Hz..0.24·rate (SVF stability limit), 3.5× make-up gain then soft-saturated (knee 0.8) → peak ≤ `amp`; deterministic. |
| `read_wav` | Parses RIFF/WAVE PCM16 (mono or stereo, any rate 1..2 MHz), walking chunks (`fmt `, `data`, skipping unknown chunks like LIST), clamps a data size that overruns the file, stores frames as f64 in −1..1 (mono fills both `l` and `r`). | Malformed / unsupported (non-PCM, 8/24-bit, >2 ch, no fmt/data) → empty `WavData` (`len 0`), never traps; only a missing/unreadable file fails `std.sys.IoError`. |
| `add_wav` | Sums a `WavData` into the mix at `start` s, linear-interpolating resample `wav.rate → m.rate`, × `gain`, linear pan law, clipped to mix bounds. | empty wav / NaN / `gain==0` / outside buffer → no-op; negative start plays the tail. |
| `apply_fade` | Cosine fade-in over `[0, fade_in]`, cosine fade-out `[fade_out_start, fade_out_end]`, silent after. | NaN/reversed windows are ignored; never NaN gains. |
| `normalize` | Scales the mix so `peak == target` (target clamped to 0..1). | silent mix or non-positive/NaN target → no-op. |
| `soft_clip` | Smooth knee: identity for \|x\| ≤ threshold, then `t + (1−t)(1−e^{−(\|x\|−t)/(1−t)})` approaching ±1. | threshold clamped 0.05..0.999; NaN samples → 0, ±inf → ±1; non-finite threshold → no-op. |

## 3. The score (`examples/score/main.blood`)

46.0 s, 48 000 Hz stereo, 16-bit. **D minor / D phrygian**, 65.2 BPM (half-time feel):
beat = 0.92 s, beat k at `0.92·k`, 50 beats = 46.0 s. Every event snaps to the grid.

### Buses and master chain

```
bed   pads (5-6 note chords, 3 CSV voices each), D1/D2 sub drone, wind/whisper, bell arps,
      D bass pulses, hats, risers          -> dotted-8th ping-pong + hall reverb (0.38, 3.6 s)
lead  bells: 5.52 cue, 14.72 hit, Act IV motif, launch chime, 40.48 tagline bell
                                           -> 8th ping-pong + longer hall (0.55, 4.2 s)
drums heartbeat, kicks, snares, claps, impacts, booms, subs -> dry
fin   final thump at 45.08 (added after the fade)
```

1. `automate_bed` — slow smoothstep gain automation on the bed (0.58–0.66 in Act I,
   0.78–0.86 in Act II, 1.05–1.10 in the Act III groove, 0.76–0.78 in Act IV,
   1.06 for the 37.72 launch chord) so the arrangement has a real dynamic arc.
2. `lead × 1.50`.
3. `apply_fade(in 12 ms, out 42.50 → 45.86)` on bed / lead / drums (the 0.00 heartbeat
   must land at full weight; the final thump is added after this fade).
4. `instrument = bed + lead + drums + fin` → `soft_clip(0.86)` (only ~0.3 % of samples
   touch the knee — the stacked impact transients) → `normalize(0.94)` →
   **`out/launch_score.wav`**.
5. Voice stems → `out/launch_audio.wav` (see §4).

### Cue sheet as composed

`b(k)` = 0.92·k seconds. Levels are the `amp` arguments of the bframes.audio calls.

| time (beat) | event |
|---|---|
| **ACT I — THE DROP (0.00–9.20)** | |
| 0.00–8.28 (b0–b9) | heartbeat lub-dub every beat: 0.62 at 0.00 then 0.47 (lub 104→52 Hz, dub +0.24 s 86→46 Hz) |
| 0.00–9.7 | wind: three `add_whisper` layers (pan −0.55/+0.55 formant 470/545 Hz amp 0.16, low 235 Hz 0.095) |
| 0.00–9.5 → 2.76 | D1 (36.7 Hz) sine drone 0.04 fading in over 5.5 s; D2 (73.4 Hz) triangle pair, one voice +0.6 % (~10 cents) sharp, 0.04 each panned ±0.35, from 2.76 |
| 4.60 (b5) | pad D3 A3 D4 A4 enters, amp 0.28, attack 1.9 s, release 1.6, detune 6 c; at 5.52 F4+D5 join (0.10) — the minor third arrives with the bell |
| 5.52 (b6) | lead bell D6, amp 0.21, 3.6 s, pan +0.20 (inharmonic partials 2.01/2.76/3.4/5.4) |
| 8.05–9.20 | sub riser 55→110 Hz amp 0.085 (swell into Act II) |
| **ACT II — THE LANGUAGE (9.20–21.16)** | |
| 9.20 (b10) | hit: impact 0.36 + crash 0.14 |
| 11.04 (b12) | hit: impact 0.32 + crash 0.13; 8th-note bell arp starts: D5 F5 A5 C6 A5 F5 D5 E5 (11.04 … 14.72, amp 0.27, 1.8 s, alternating pan ±0.32) |
| 12.88 (b14) | hit: impact 0.38 + crash 0.15; soft offbeat hats start (beat+0.46, 0.08, until 18.40) |
| 14.72 (b16) | **big hit**: impact 0.50 + boom 0.27 + kick 0.50 + crash 0.26 + bells D6 0.23 / D5 0.18 (lead) |
| 9.20–18.40 | heartbeat continues softly (b10–b18, amp 0.34) |
| 9.20–21.4 | pads: Dm [D3 A3 D4 F4 A4 D5] 0.33 → Eb/D [D3 Eb4 G4 Bb4 Eb5] 0.33 (from 14.72) → Dm lift [D3 A3 D4 A4 D5] 0.14 from 19.0 |
| 15.64–18.40 | arp 2 (6 eighths): D5 A5 F5 E5 D5 A5 |
| 18.40–21.16 | kick every beat 0.62 / 0.68 / 0.74; 8th hats; D2 bass pulses 0.085; arp 3 climbing D5 E5 F5 G5 A5 Bb5 (0.28) |
| 20.24–21.16 | snare roll: 7 hits 0.12 → 0.40 (8ths then 16ths) |
| 19.32–21.16 | riser 130→520 Hz 0.19 (+ 260→1040 Hz 0.08 from 20.24) |
| **ACT III — THE PROOF (21.16–31.28)** | |
| 21.16 (b23) | impact 0.56 + kick 0.52 + crash 0.30 |
| 21.16–28.52 | groove: kick every beat 0.80 (b24–b30) + ghost kicks +0.69 (0.32 on even beats); half-time backbeat clap 0.52/0.54 + snare 0.34/0.36 at 23.00 (b25) and 26.68 (b29); 16th hats (offbeat 0.115, on-beat 0.075, others 0.055); bass pulse per beat: D1 sine 0.095 + D2 tri 0.125, D2 8th 0.075, D3 16th 0.045; 8th-note arp lead (16 notes, 0.33): D5 F5 A5 D6 C6 A5 F5 A5 / D5 F5 A5 D6 E6 D6 C6 A5; pad dm1 0.34→0.32, detune 8–9 c |
| 28.29 / 28.405 | snare pick-up 0.18 / 0.25 |
| 28.52 (b31) | break hit: kick 0.72 + snare 0.46 + crash 0.28, bass D1 0.09 + D2 0.09 → **drums drop out** |
| 28.52–31.28 | dropout: Eb/D pad [D3 Bb3 Eb4 G4 Bb4 Eb5] 0.30 detune 11 c; riser 95→380 Hz 0.21 + 220→880 Hz 0.085 (29.44→31.28); arp tail Eb5 G5 Bb5 A5 C6 (0.26→0.235) rising to the leading tone C6 → D6 at the impact |
| **ACT IV — THE HAND (31.28–46.00)** | |
| 31.28 (b34) | impact 0.58 + boom 0.24 + kick 0.52 + crash 0.24; bell D6 starts the descending motif |
| 31.28–42.4 | warm Dm(add9) choir pad [A2 D3 F3 A3 E4 A4] 0.38, attack 1.2, release 2.0, detune 9 c (all notes ≥ 110 Hz; the sub is mono D1) + upper choir [D4 A4 D5 E5] 0.18 detune 15 c (32.5→41.55) + D1 drone 0.045 / D2 pair 0.04; breath layers (formant 600/740 Hz, 0.13) |
| 31.28–36.80 | bell motif on every beat: D6 0.25, C6 0.19, A5 0.19, F5 0.19, A5 0.18, D6 0.20, C6 0.18 (lead, pans ±0.3) |
| 31.28–44.16 | heartbeat on every beat, thinning 0.54 → 0.15; half-time kicks 33.12, 34.96, 36.80, 37.72, 39.56 (0.52–0.70) |
| 37.72 (b41) | **launch chord**: pad layer [A3 D4 F4 A4 E5] 0.24 (attack 0.18 s) + boom 0.34 + kick 0.70 + small crash 0.12; chime D6 0.25 at 37.72, A6 0.11 at +0.14, E6 0.10 at +0.28; then bells A5 (38.64), F5 (39.56) |
| 40.48 (b44) | tagline: deep sub — boom 0.20 + D1 sine swell 0.12 (2.3 s) — with bell D6 0.25 (4.5 s) + D5 0.11; heartbeat 0.44; echo bell A5 at 41.40 |
| 42.32 → 44.16 | strips to heartbeat alone: 0.33 (42.32), 0.24 (43.24), 0.15 (44.16) under the master fade 42.50 → 45.86 |
| 45.08 (b49) | **final sub thump** (fin bus, after the fade): kick 0.46 + D1 sine 0.21 (0.88 s, release 0.62) + D2 tri 0.10 → last non-zero sample 45.96, exact digital silence from 45.97 to 46.00 |

### Balance (measured, instrumental)

Band energy shares in the loudest window (groove 22–28 s) against a reference
professionally produced soundtrack (`work/score/` calibration, total −13.9 dBFS):

| band | groove 22–28 s | launch 37.8–40.3 s | reference loud window |
|---|---|---|---|
| sub 20–60 Hz | 21 % (−20.3 dBFS) | 15 % (−22.0) | 12 % |
| bass 60–150 | 43 % (−17.2) | 27 % (−19.5) | 39 % |
| low-mid 150–400 | 12 % (−22.7) | 22 % (−20.4) | 25 % |
| mid 400–1500 | 19 % (−20.9) | 31 % (−18.9) | 21 % |
| high 1.5–5 k | 2.9 % (−28.9) | 4.5 % (−27.2) | 1.1 % |
| air 5–12 k | 0.7 % (−35.1) | 0.7 % (−35.2) | 0.6 % |
| top 12–22 k | 0.9 % (−33.9) | 0.3 % (−38.4) | 0.3 % |

Pads are kept ≥ 110 Hz (A2) so the low end stays clean; the only sub content is the
mono D1 drone / bass pulse / kick / impacts. Reverb is darkest on the low end by
construction (comb + low-passed feedback) and only the bed and bells are sent to it —
the drums stay dry and punchy. Stereo (instrumental): L/R RMS within 0.12 dB in every
act, correlation 0.87–0.91, side/mid −11.6…−13.4 dB. The mono narrator centres the
voiced mix (correlation 0.98, L/R within 0.02 dB).

## 4. Voice stems: contract, auto-detection, ducking

`assets/voice/manifest.txt` holds lines `name start_s dur_s` (`#` comments and blank
lines ignored, extra columns ignored, tabs/spaces tolerated). For each entry the
program checks `assets/voice/<name>.wav`, reads it with `read_wav` (48 kHz mono PCM16,
any rate is resampled on the fly by `add_wav`), and sums it at `start` s with
`VOICE_GAIN = 2.20` (the stems arrive at −3 dBFS peak / ≈ −19.5 dBFS RMS; +6.8 dB puts
the narrator ≈ +5 dB over the ducked music in the speech band, and the master
`soft_clip(0.90)` shaves the rare stem peaks above 0.9). If `<name>_whisper.wav` exists
next to a stem (it is NOT listed in the manifest) it is layered at `WHISPER_GAIN = 0.35`
(≈ −9 dB of its own −9 dBFS peak, i.e. ~−14 dB under the voice) panned −0.40 / +0.40
alternately; the whisper stems are uncorrelated with the lead stems (checked: |max
cross-correlation| < 0.001) so they add air, not comb filtering.

**Speech-gated ducking.** The music is ducked from the stems' own speech activity, not
from the manifest windows, so the score swells back between phrases and in pauses:

1. For every loaded stem, 10 ms hops are measured (20 ms RMS of the stem's mono sum);
   frames above 0.02 (−34 dBFS) open a gate with 15 ms pre-roll and 45 ms hold
   (`stem_activity`).
2. `duck_to_gate` follows the gate per sample with exponential attack 45 ms / release
   350 ms and multiplies: **bed ×(1 − 0.62·env)** (−8.4 dB: pads, arps, bass, hats,
   risers, wind), **lead and drums ×(1 − 0.36·env)** (−3.9 dB: bells, heartbeat, kicks,
   snares, impacts). `fin` (the 45.08 thump) and the voice are never ducked.
3. `audio = bed_ducked + lead + drums + fin + voice` → `soft_clip(0.90)` →
   `normalize(0.95)` → **`out/launch_audio.wav`** (48 kHz stereo PCM16, 46.000 s).

Measured with the delivered stems (11 mixed): in the narration windows the voiced mix
rises +1.2 … +8.7 dB RMS over the instrumental; in the 300–3400 Hz speech band the
voice sits ≈ +4.5 … +6 dB above the ducked music in the busiest sections (groove v4,
launch v7) and more elsewhere. Overall audio: peak 0.950, RMS −13.44 dBFS, crest
13.0 dB (reference soundtrack: RMS −15.8, crest 14.3), 0 samples ≥ 0.999, tail identical
to the instrumental (silence from 45.97 s).

With **no** stems present the program writes `launch_audio.wav` byte-identical to
`launch_score.wav` (verified with `cmp`).

## 5. QA oracle (`work/score/`, python — never a product dependency)

* `qa.py <wav> [png]` — parses the WAV with the stdlib `wave` module, prints header
  fields (channels, rate, bits, frames, duration, bytes), peak in int16 counts and as
  a fraction, count of samples ≥ 0.9999, per-act RMS / peak / spectral centroid,
  per-second RMS list, first/last samples, cue-time band magnitudes (heartbeat 50–110 Hz
  at 0.00 and 2.76, wind formant vs 4 kHz, bell D6 partials at 5.52 / 31.30, arp pitches
  at 11.04 / 11.50, kick 18.40, backbeat claps, impacts 21.16 / 31.28, bell motif
  D6/C6/A5, launch chime D6+A6+E6, tagline bell + sub, heartbeat 42.32/43.24/44.16,
  final thump 45.08, silence 45.97+), top spectral peaks, and draws the PNG:
  top = waveform peak per column + 3× RMS envelope, bottom = 30 Hz–16 kHz log-frequency
  spectrogram (FFT 4096, −90…−10 dB, oxblood→ember→bone colormap) with beat grid and act
  markers.
* `bands.py` — sub/bass/low-mid/mid/high/air/top band shares + absolute dBFS per act and
  per section.
* `busqa.py` — per-bus per-second RMS table from the `--buses` WAV dumps.

Result highlights (instrumental, `work/score/qa_report.txt`): 46.0000 s, 48 000 Hz,
stereo, 16-bit, 2 208 000 frames, 8 832 044 bytes; peak 0.9400 (30 801 / 32 767);
RMS −15.93 dBFS; 0 clipped samples; per-act RMS −21.1 / −16.5 / −13.9 / −15.4 dBFS;
per-second RMS arc −20 → −23 → −20 → −12 (big hits) → −13.6 (groove) → −17 (drop-out)
→ −11.5 (31.28) → −13 (launch) → −25 → −30 → −39 (fade) → −18 (final thump); last 30 ms
digital zero.

## 6. Performance

Single-threaded, measured on this machine from the repo root (`./build/score`):
**≈ 3.0 s wall** (2.5 s user CPU) for 46 s at 48 kHz with 11 voice stems — 3.06 s,
2.73 s, 3.18 s on three runs, up to ~6 s when other agents' builds load the machine —
against the 10 s budget. `bloodw build -o build/score launch_score.main` takes ~6 s
cold and is cached (<0.1 s) afterwards. The dominant costs are the two reverb banks
(2 × 2.2 M samples × 12 filters) and the pad voices (~35 M voice-samples); bell
partials stop early once they fall below −80 dB.

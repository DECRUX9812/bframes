# assets/voice — the narrator stems

Spooky, deep, classy narrator for the bframes launch film. Eleven lines, each generated **separately**
with the machine's local TTS, trimmed, tuned and baked with a subtle dark ambience so every stem sits
inside the score. No cloud TTS, no paid API, no third-party audio libraries (ffmpeg + numpy only, in
`work/voice/`).

```
assets/voice/manifest.txt   one line per stem:  name start_s dur_s   (dur = actual stem duration, 2 dp)
assets/voice/v1.wav … v8.wav          48 kHz · mono · 16-bit PCM · peak −3.0 dBFS · 0–7 ms lead · 0.3–0.55 s tail
assets/voice/v1_whisper.wav  v2d_whisper.wav  v4_whisper.wav  v8_whisper.wav   optional breathy doubles (same length as the stem, peak −9 dBFS)
```
The score (`examples/score/`) reads `manifest.txt`, places every `<name>.wav` at its `start_s` (gain 0.90),
ducks the bed under the stem windows, and auto-detects `<name>_whisper.wav` next to a stem (gain 0.50, panned ±0.35).

## Voice, model, takes

- **Engine**: local LFM3 omni 2B (`lfm3-omni-2b`, llama.cpp router `http://127.0.0.1:8086/tts`, Vulkan on the Radeon).
  Raw output: 24 kHz mono WAV. The model's chat template offers only `male` / `female` (a `language` field is ignored);
  **`male`** was chosen — raw median f0 ≈ 90–120 Hz (vs ≈ 178 Hz for `female`). `seed` varies prosody/pace.
- **Takes kept for review**: `work/voice/takes/` — 44 main takes (11 lines × seeds 42/7/13/2025) + 26 spelling probes
  (v4/v7/v5/v6) + a v7 probe grid. Every take was scored with two ASR oracles (faster-whisper `base.en` + LFM3 omni)
  and "listen-by-numbers" (`work/voice/analyze.py`: duration, lead, internal pauses, active speech, f0, rms).
- **Pronunciation**: the model mangles hyphenated letter names. Measured: `"B-frames"` → "B off-frames"/"B.R. frames";
  `"F-frames..."` → swallowed ("3 written"); bare `"B frames"` at sentence start → sometimes "Buh/Bar/Out frames".
  Reliable spoken spellings (both oracles agree): **`"B frames"`**, **`"F frames"`**, and especially **`"Bee frames"`**.
  So the TTS input differs from the written copy for v4 and v7 only (table below). No "GPU": v6 says "No graphics card."

| stem | cue s | stem dur s | speech ends (abs) s | window end s | take used | TTS input (spoken spelling) | on-screen line |
|---|---|---|---|---|---|---|---|
| v1  | 2.85  | 3.23 | 5.58  | 9.20  | `raw/v1_a_s42`      | Every frame begins as a single line. | Every frame begins as a single line. |
| v2a | 9.30  | 1.40 | 10.21 | 11.05 | `raw/v2a_a_s42`     | No editor. | NO EDITOR. |
| v2b | 11.14 | 1.65 | 12.26 | 12.90 | `raw/v2b_a_s42`     | No timeline. | NO TIMELINE. |
| v2c | 12.98 | 1.85 | 14.38 | 14.75 | `raw/v2c_b_s13`     | No after effects. | NO AFTER EFFECTS. |
| v2d | 14.82 | 1.49 | 15.81 | 16.55 | `raw/v2d_a_s42`     | Just Blood. | JUST BLOOD. |
| v3  | 16.66 | 4.08 | 20.41 | 21.30 | `raw/v3_b_s13`      | Every frame is a tree. Every node — a shape. | Every frame is a tree. |
| v4  | 21.50 | 4.40 | 25.55 | 25.80 | `raw/v4_b_s7`       | This is **B frames**. **F frames**. Rewritten in Blood. | fframes, but in Blood. |
| v5  | 25.95 | 5.61 | 31.16 | 31.30 | `raw/v5_b_s7`       | A rasteriser. Typography. Motion. Sound. The whole stack — written in Blood. | RENDERED BY BLOOD. |
| v6  | 31.55 | 6.41 | 37.49 | 37.70 | `raw/v6_a_s42`      | No graphics card. No dependencies. One language, from the first pixel to the last heartbeat. | It's written in Blood. |
| v7  | 37.90 | 2.81 | 40.45 | 40.45 | `v7probe/bee_s13`   | **Bee frames**. Out now. Written in Blood. | bframes — OUT NOW |
| v8  | 40.55 | 2.37 | 42.47 | 43.60 | `raw/v8_b_s7`       | Make something that bleeds. | Make something that bleeds. |

`assets/voice/manifest.txt` (durations = actual file length, rounded to 2 dp):
```
v1 2.85 3.23   v2a 9.30 1.40   v2b 11.14 1.65   v2c 12.98 1.85   v2d 14.82 1.49   v3 16.66 4.08
v4 21.50 4.40  v5 25.95 5.61  v6 31.55 6.41    v7 37.90 2.81    v8 40.55 2.37
```
(one per line in the file, no header).

## Processing (reproducible)

All steps live in `work/voice/`; `cd work/voice && ./build_all.sh` rebuilds every file in `assets/voice/`.

1. **Generate a raw take** (`work/voice/say.py`): POST `{"model":"lfm3-omni-2b","voice":"male","input":<text>,"seed":<seed>,"repeat_penalty":1.05}`
   to `http://127.0.0.1:8086/tts` → 24 kHz mono WAV in `work/voice/takes/raw/` (no `lfm3-say` polish chain — done ourselves).
2. **Edit** (`work/voice/edit.py`, numpy, no synthesis): trim leading silence to 10 ms (final stems 0–7 ms),
   trim trailing silence to 150 ms post-roll, tighten over-long TTS pauses (internal silence runs ≥ `minpause`
   are shrunk to `clamp(dur·keepfrac, keepmin, maxkeep)`, 4 ms cosine splices), write 24 kHz float WAV.
   Tightening was only used where the raw take was over the line's window: v3 (0.65→0.39, 0.30→0.18 s), v4 (0.53→0.21, 0.52→0.21),
   v5 (0.58→0.15, 0.50→0.15, 0.20→0.10, 0.54→0.15, 0.39→0.15), v6 (0.34→0.13, 0.46→0.18, 0.28→0.11), v7 (0.56→0.13, 0.58→0.13).
   v1, v2a–v2d, v8 keep their natural pauses untouched.
3. **Voice chain** (`work/voice/process.py`, ffmpeg 8.0.1 filter_complex, 48 kHz float internal, default values):
   ```
   aresample=48000:resampler=soxr:precision=28,aformat=sample_fmts=flt:channel_layouts=mono,
   highpass=f=70:poles=2,                       # rumble out
   bass=g=2.3:f=160:t=q:w=0.7,                  # chest / low shelf +2.3 dB @ 160 Hz
   equalizer=f=350:t=q:w=1.4:g=-1.8,            # mud cut
   equalizer=f=3200:t=q:w=1.2:g=1.6,            # presence +1.6 dB
   deesser=i=0.35:m=0.5:f=0.55,                 # de-ess sibilance
   asetrate=48000*0.915,aresample=48000:resampler=soxr,atempo=1.092896,   # pitch −1.54 st, length restored (−1.92 st v8)
   atempo=<compress>                            # gentle time compression only where needed: v4 1.05, v5 1.12, v6 1.12, v7 1.12, v8 0.97 (slower)
   acompressor=threshold=-22dB:ratio=2.8:attack=8:release=160:knee=6:makeup=2.5,   # valve-style levelling (tuned per stem)
   volume=1.5dB,asoftclip=type=tanh:threshold=0.55:oversample=4                   # light saturation on peaks
   ```
   **Dark ambience send**: the wet copy is the post-chain voice through
   `aecho` (2 stages, 10 dense taps 31–401 ms, decays 0.28–0.55) → `lowpass=f=3400:poles=2,highpass=f=260:poles=2`;
   the send is calibrated per stem so that wet RMS / dry RMS over the active speech = **10%** (`v2d` 4.5% = driest/closest,
   `v7` 9%, `v8` 13% = widest), then `amix=inputs=2:normalize=0`.
   **Tail + level**: trim to (dry speech end + reverb tail + `tail`), 4 ms fade-in, 120 ms fade-out, gain to peak **−3.00 dBFS**,
   `-ar 48000 -ac 1 -c:a pcm_s16le -map_metadata -1 -fflags +bitexact`.
   Per-stem deviations (all in `work/voice/build_all.sh`, values also in `work/voice/qa/proc_<stem>.json`):
   v1 ratio 2.4/makeup 2.0/drive 1.0 · v2a thr −18/ratio 1.2/makeup 1.0/drive 0 · v2b ratio 1.0/makeup 1.0/drive 0 ·
   v2d wet 4.5%, tail 0.30 s, shelf +1.8, presence +1.9, rev_lo 300 · v3 thr −26/ratio 3.4/makeup 4.2/drive 2.6 +
   `alimiter=limit=0.45:latency=1` · v4 compress 1.05, tail 0.38, ratio 3.0/makeup 3.2/drive 2.0, limiter 0.5 ·
   v5 compress 1.12, ratio 3.0/makeup 3.2/drive 1.8 · v6 compress 1.12, wet 11% · v7 compress 1.12, tail 0.25, wet 9%,
   thr −26/ratio 3.4/makeup 4.0/drive 2.4, limiter 0.45 · v8 pitch 0.895 (−1.92 st), tempo 0.97, shelf 2.8, presence 1.2,
   ratio 2.2/makeup 1.2/drive 0.5, wet 13%, tail 0.50 s. Levelling was chosen so all stems land at −19.5 ± 1.2 LUFS.
4. **Whispered doubles** (`work/voice/whisper_layer.py`, ffmpeg only, for v1, v2d, v4, v8): from the stem's dry premaster —
   breath = pink noise (900–5200 Hz) × voice waveform (`amultiply`), articulation = voice high-passed 700–1200 Hz + presence lift;
   branches mixed 55/45 RMS, short air echo (47/89/151 ms), padded to the main stem length, 250 ms fade-out, peak −9 dBFS.
   Envelope correlation with the main stem 0.91–0.94; energy sits 600–4800 Hz. They are a breathy shadow of the line
   (not an intelligible second voice) — delete the four `*_whisper.wav` files if the mix prefers the narrator alone.

## Bob companion film — `bob1..bob3` (`manifest_bob.txt`)

Same narrator (`male`), same `work/voice/process.py` chain, same format (48 kHz mono s16, peak −3.00 dBFS, lead ≤ 15 ms).
Built by `work/voice/build_bob.sh` from raw takes in `work/voice/takes/bob/`; the 11 launch stems and `manifest.txt` are untouched.
`manifest_bob.txt`: `bob1 0.90 4.06` / `bob2 18.60 3.55` / `bob3 22.25 2.46`.

| stem | start s | dur s | dry speech ends abs s | audible tail ends abs s | LUFS | TTS input (= on-screen copy) | take |
|---|---|---|---|---|---|---|---|
| bob1 | 0.90  | 4.06 | 4.44 | 4.70 | −19.6 | Bob. A three-D modeller and path tracer — rewritten in Blood. | `bob/b1_s13` |
| bob2 | 18.60 | 3.55 | 21.60 | 21.80 | −19.4 | One point one six megabytes. Rebuilt in Blood. | `bob/b2_s7` |
| bob3 | 22.25 | 2.46 | 24.11 | 24.37 | −20.1 | Bob, rebuilt in Blood. | `bob/b3_s42` |

- bob1 raw speech was 4.94 s (needed ≤ ~3.6 s from cue 0.90): the two phrasing pauses (0.58 s after "Bob.", 0.37 s before "rewritten") were
  tightened to 0.12 s and the line time-compressed ×1.20 (net), ratio 3.1 / makeup 3.4 / drive 2.1 dB / limiter 0.5. Pitch −1.54 st.
  No words were dropped. `"three-D"` was read correctly as "3D" (both oracles); `"modeller"` English spelling → "modeler"/"modeller".
- bob2 raw 3.84 s → one 0.51 s pause tightened to 0.13 s, ×1.08; the take is naturally hot, so levelling was lightened
  (ratio 1.0 / makeup 1.0 / no drive). "One point one six" reads as 1.16 (both oracles), "megabytes" verified (not "megabites").
- bob3 "short, deep" (v8 treatment): pitch factor 0.895 (−1.92 st), tempo ×0.97, shelf +2.8 dB, wet 12 %, tail 0.45 s, limiter 0.48.
- ASR re-check of the processed files: `assets/voice/asr_check_bob.txt` (whisper base.en + LFM3 omni both correct for all three).

## QA (see `work/voice/REPORT.md`, `work/voice/qa/`, `work/voice/voice_overview.png`, `voice_spectrograms.png`)

- ffprobe: every stem and whisper file is `pcm_s16le · 48000 Hz · 1 ch · 16 bit`; main stems peak −3.00 dBFS, whisper −9.0 dBFS;
  no samples at full scale, |DC| < 0.001, first/last sample 0, no clipping.
- Lead silence 0.0–6.7 ms; internal splices click-free (edit max|Δ| below the premaster's natural max|Δ|).
- Speech ends inside every line's window. Measured with the conservative 2%-of-peak envelope (includes the reverb decay) the worst case is v7: 40.45 s vs 40.45 s window end; dry speech ends at 40.19 s (v4 25.31, v5 30.95, v6 37.42). Stem tails ≤ 0.53 s.
- ASR re-check on the *processed* stems (both oracles, `work/voice/asr_check.txt`): all 11 lines transcribed correctly,
  including v4 "B-frames, F-frames, rewritten in blood" and v7 "B-Frames, out now, written in blood".

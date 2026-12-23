# guide_voice — narrator stems for the beginner guide film

Nine lines, each generated separately with the machine's local LFM3 omni TTS
(`lfm3-omni-2b`, `voice: male`, seed 42, `http://127.0.0.1:8086/tts`), then
trimmed / processed by the same numpy + ffmpeg chain as the launch narrator:
lead/tail silence trim, pause tightening, pitch 0.915, gentle time compression
(1.05–1.08), EQ, compressor, dark ambience send, peak −3.0 dBFS, 48 kHz mono
16-bit. No cloud TTS and no audio libraries beyond numpy + ffmpeg in this
folder; the score that mixes them is pure Blood (`examples/guide_score`).

```sh
cd work/guide_voice   # local work scripts, same pattern as work/voice for the launch narrator
python3 say.py takes/raw/v1.wav "This video is a Blood program. Here's the language in under a minute." male 42
# ...same for v2..v9 (the exact lines are in the table below)
python3 process.py v1 takes/raw/v1.wav compress=1.08
# ...each stem; v7 compress=1.05, v9 compress=1.05, the rest 1.08
python3 whisper_layer.py v1 7
python3 whisper_layer.py v5 7
python3 whisper_layer.py v9 7
```

Outputs land in `assets/voice_guide/` (`v1.wav` … `v9.wav`, optional
`*_whisper.wav`) and are placed by `assets/voice_guide/manifest.txt`:

| stem | start s | stem dur s | speech volume | line |
|---|---|---|---|---|
| v1 | 0.25 | 4.54 | "This video is a Blood program. Here's the language in under a minute." |
| v2 | 4.80 | 6.58 | "Blood is a systems language. Native speed, compile-time memory checks, and no garbage collector." |
| v3 | 11.80 | 3.72 | "Every program starts at main, and returns an exit code." |
| v4 | 16.20 | 5.04 | "Values have types, and let binds them. The compiler checks every one." |
| v5 | 21.80 | 7.15 | "Blood has no exceptions. Errors are values. The question mark passes one up. Catch handles it." |
| v6 | 29.80 | 5.27 | "Functions declare what they need, and how they can fail. It's all in the signature." |
| v7 | 36.80 | 5.22 | "Borrow a value. Change it with mut. Or move it and hand over ownership." |
| v8 | 43.80 | 5.55 | "Start a project with blood new app. Test it, build it, run it. One toolchain." |
| v9 | 49.80 | 4.29 | "That's Blood. Your first program is one command away." |

(Check `assets/voice_guide/manifest.txt` for the authoritative start times;
the numbers above are the values the score reads.)

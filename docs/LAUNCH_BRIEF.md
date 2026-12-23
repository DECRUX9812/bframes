# bframes — LAUNCH BRIEF (wave 2)

Owner directive (Decrux): launch **both repos together** — bframes and the sibling session's
repo (Blood Lang End-to-End). The launch piece must be **next level**, with **no AI-slop voice**,
**proper voice and sounds**, and **spooky Blood vibes**.

This brief is the single source of truth for copy, timing, look and sound. The film, the score
and the voice all follow the **same beat grid**.

- Film: 1920x1080, 30 fps, 46.0 s = **1380 frames**. Output `out/launch.mp4`.
- Score: 46.0 s, 48000 Hz stereo WAV -> `out/launch_score.wav` (then mixed voice -> `out/launch_audio.wav`).
- Beat = **0.92 s** (65.2 BPM, half-time feel), beat k at t = 0.92 * k. 50 beats = 46.0 s.
- Nothing ships outside Blood: visuals, motion, audio synthesis, mixing, WAV I/O are all Blood
  (`bframes.*`). ffmpeg is allowed only as the final H.264 muxer invoked from Blood
  (`bframes encode` / `bframes render`). TTS voice stems are generated once by an external local
  model (the machine's `lfm3-say`), processed and placed by Blood.

## Repo facts (use real ones)

- bframes: fframes (github.com/dmtrKovalenko/fframes, "video vibe coding framework that is actually
  fast") reimplemented 100% in Blood. Modules: `canvas` (AA rasteriser, RGB24, polygons, strokes,
  gradients, clips), `text` (pure-Blood TTF->SDF baker + SDF renderer), `scene` + `render`
  (declarative tree, transforms, paths, alpha, clips), `easing` + `anim` (23 easings, cubic-bezier,
  keyframe tracks, tween/pulse/stagger), `audio` (synth, drums, pads, risers, impacts, reverb, WAV),
  `video` + `cli` (`bframes render <entry> out.mp4 --workers N`, `bframes encode`, `bframes ppm2png`,
  `bframes render-parallel`, `bframes bake-font`).
- Measured (trust these, don't invent new numbers unless measured): 1080p hello-world (300 frames)
  rendered on 6 workers at 163 fps render, 8.05 s end to end incl. x264 encode. `bframes` binary is
  pure Blood, links only libc/libm. Zero third-party packages.
- Sibling repo (Blood Lang End-to-End): final name/URL/copy **TBD — keep a single
  `const PARTNER_LINE: str = "..."` in `examples/launch/main.blood` so it can be patched in one
  place.** Default placeholder: `"Blood, end to end."`

## Visual identity

Palette (use these exact bframes.color.hex values):

- `void` #060308 (near-black background), `coal` #0f0a12, `oxblood` #4a0a12
- `blood` #a30f1c, `arterial` #ff2a3c, `ember` #ff6b4a
- `bone` #efe6d8 (primary light text), `mist` #8a8794 (secondary text), `ash` #4a4552
- cold code accent `frost` #cfe3ff (only for code lines, used sparingly), `wire` #2a2029 (hairlines)

Fonts (already baked in `assets/fonts/`):
- `anton.bfont` — display. Huge condensed uppercase. Tracking slightly tight (-2% of size) for big
  headlines, normal otherwise.
- `openmono-brand-700.bfont` — "bframes" wordmark, labels, stats numbers.
- `openmono-cond-500.bfont` — small tracked-out caps supers ("01 / THE DROP", "MOTION", "TYPE").
- `openmono-kinky.bfont` — body / code. `openmono-kinky-italic.bfont` — captions, asides, quotes.

Motifs:
- **The Drop** — one bead of blood: soft ember glow (radial gradient, transparent -> oxblood at low
  alpha), body orb (radial gradient: highlight off-centre top-left ember -> arterial -> blood ->
  oxblood -> near-black rim), small specular highlight ellipse, thin rim light bottom-right.
  It pulses with the heartbeat (period 0.92 s; double-beat envelope at phases 0.05 and 0.30:
  `exp(-a*a) + 0.55*exp(-b*b)` like a lub-dub). It is the film's heartbeat and appears in every act.
- **The Pulse** — a thin ECG-like polyline across the frame (arterial, 3 px, alpha ~0.8): flat line
  with a QRS spike that travels / draws in sync with the heartbeat.
- **Drips** — 3–7 thin vertical capsules (width 3–6 px, round caps) sliding slowly down the frame in
  the dark, arterial at low alpha, different speeds/starts.
- **Fog** — big soft radial gradients (oxblood / cold coal) drifting; vignette always on (radial
  gradient transparent centre -> black alpha ~0.55 edges). Grain: deterministic sparse 1–2 px
  translucent bone/ember dots (hash per frame, subtle, ~150–400 dots, alpha 0.02–0.06).
- **Rules & registration marks** — 1 px `wire` horizontal rules, corner ticks, tiny mono index
  numbers ("01", "FRAME 0276", timecode) for a clinical/archival feel against the gore.
- Contrast is key: enormous bone/arterial type on near-black; lots of negative space; slow camera
  moves (scale / translate with EaseInOutCubic); no busy bouncing clutter. Typography is the
  "voice" on screen; narration is sparse.

## The film — scenes, copy, cue sheet (46.0 s, 1380 frames @ 30 fps)

Use `t = f.seconds()`; beat k at 0.92k. Snap every entry to round(t*30) frames. Every text line
has a role: keep line lengths inside safe margins (>= 96 px side margins, >= 72 px top/bottom).

### ACT I — THE DROP (0.00 – 9.20 s, beats 0–10, frames 0–276)

- 0.00–1.84: black. Grain. Vignette. Faint index top-left `bframes` (openmono-brand, 26 px, mist)
  and top-right `01 / THE DROP` (openmono-cond, 22 px, tracked, mist). A single point glow grows
  at centre (960, 500): glow radius bursts outward on every heartbeat (0.00, 0.92, 1.84) then
  settles; the Drop bead grows r 2 -> 14 px over 1.84–4.60. Drips begin around 3.0.
- 2.76 (beat 3): caption fades up under the drop (openmono-kinky-italic, 40 px, bone): 
  **"Every frame begins as a single line."** (fades/slides up, gone by 5.6).
- 4.60–9.20: The Drop grows 14 -> 30 px, glow swells; slow push-in: everything (drop, glow)
  scales via camera 1.0 -> 1.18 around centre while a radial fog wakes behind it (oxblood glow
  radius 200 -> 720 px, low alpha). 
- 5.52–8.28: The Pulse line draws across the frame (from x=0 to x=1920 over 5.52–8.28, EaseInOutCubic)
  behind the drop, with heartbeat spikes at beats 6, 7, 8 (5.52, 6.44, 7.36) travelling with the
  draw head. Spike amplitude pulses; flat baseline alpha low.
- 8.28–9.20: everything dims slightly / holds tension before the cut. Small mono text bottom-right:
  `bframes.video.spec(1920, 1080, 30, 1380)` (openmono-kinky, 24 px, mist, italic) fades in at 8.28.
- Sound: heartbeat (lub-dub) from 0.0, sub rumble rising, breathy noise bed; pad enters 4.60.

### ACT II — THE LANGUAGE (9.20 – 21.16 s, beats 10–23, frames 276–635)

Background lifts to coal with a faint grid (dot grid or 1px wire grid every 96 px, alpha ~0.05).
The Drop relocates to left third (x=360, y=500, r=26) and stays alive, glowing, pulsing.

- 9.20 (beat 10): **"NO EDITOR."** — Anton, ~200 px, bone, left-aligned at x=760, baseline ~420.
  Slams in: scale 1.06 -> 1.0 + fade over 0.28 s EaseOutExpo. Under it mono italic mist 30 px:
  `bframes.scene.text(x, y, s, size, col)` fades in 0.15 s later.
- 11.04 (beat 12): **"NO TIMELINE."** — same treatment, second line slot (baseline ~560).
  Mono: `bframes.anim.track(keys).value(t)`.
- 12.88 (beat 14): **"NO AFTER EFFECTS."** — third slot (baseline ~700). Mono:
  `bframes.video.render_range(spec, draw)`.
- 14.72 (beat 16): **"JUST BLOOD."** — replaces the stack: Anton ~230 px, arterial (#ff2a3c),
  centred at x=960 (or left x=760 to keep composition), baseline ~540; scale 1.12 -> 1.0,
  with a red glow behind + quick flash frame (bone overlay alpha 0.5 -> 0 in 4 frames). The Drop
  swells on the hit. Mono under it (bone, 30 px): `bframes.easing.ease(.EaseOutExpo, u)`.
  Previous three lines are gone by now (they exit upward/fade at 14.5).
- 16.56–18.40 (beats 18–20): **"Every frame is a tree."** — Anton ~120 px bone, left x=140,
  baseline ~300. Under it, a live "tree builds itself" beat: mono code lines type on the left
  (openmono-kinky-italic 28 px, frost; ~5 lines, one every ~0.28 s) while matching shapes pop in
  on the right side (centred around x=1350, y=560) with `.EaseOutBack`:
  ```
  let card = scene.round_rect(0, 0, 420, 300, 36, oxblood)
      .fill(Paint.Linear(...))
      .stroke(3.0, bone)
  let drop = scene.circle(0, 0, 96, arterial)
      .fill(Paint.Radial(...))
  group([card, drop]).rotated(-6)   // -> eases to 0 deg
  ```
  Show: rounded rect with linear gradient + bone stroke pops/rotates in; the Drop orb pops on it;
  a little star/polygon and a text "BLOOD" (Anton 84) stamp join at the end. Keep it readable,
  not cluttered.
- 18.40–21.16 (beats 20–23): stats row, three big Anton numbers in bone with mono-cond labels:
  **"0"** GPU (x~380), **"0"** dependencies (x~960), **"100%"** Blood (x~1500), each arriving on
  beats 20 (18.40), 21 (19.32), 22 (20.24) with EaseOutBack scale pop (0.7 -> 1.0) + fade.
  Labels under: "GPU", "DEPENDENCIES", "BLOOD" (openmono-cond 30 px, tracked, mist). Small mono
  bottom: `// rasteriser · typography · motion · sound · video`. Build tension: everything holds
  20.9–21.16 with glow flicker.
- Sound: soft hits on the four statements (14.72 biggest), sparse arp from 11.04, light hats,
  kick every beat from 18.40, snare roll + riser 19.3–21.16.

### ACT III — THE PROOF (21.16 – 31.28 s, beats 23–34, frames 635–938)

- 21.16 (beat 23): IMPACT. Red flash -> cut to the proof. Headline top: Anton ~150 px, bone,
  centred: **"fframes, but in Blood."** (enters 21.16 with 1.08 -> 1.0 EaseOutExpo, slight bone
  flash behind). Under it mono italic mist 30 px: `bframes — video vibe coding, in Blood.`
- 21.16–25.76 (beats 23–28): **capability cards** — six rounded-rect "viewports" (approx 520x250,
  rx 22, fill coal, stroke wire 2 px, clipped content) arranged 3 columns x 2 rows below the
  headline (area roughly y=330..1010, x 120..1800). They pop in staggered by 0.30 s starting
  21.40, each with EaseOutBack, and each runs a LIVE micro-demo inside its clip:
  1. **MOTION** — an easing curve plot drawing itself (polyline sampled from
     `bframes.easing.ease(.EaseOutBack or .EaseOutExpo, u)`), dot riding the curve, grid hairlines.
  2. **TYPE** — "BLOOD" Anton ~96 px bone + rotating specimen ring / SDF chip text
     "Aa" in openmono-kinky-italic, subtle shimmer.
  3. **COLOUR** — the Drop orb pulsing with radial gradient glow (mini version).
  4. **SOUND** — 28–36 vertical bars (bone/arterial) bouncing to a deterministic beat envelope
     (mirror the score's pulse; use hash/sin functions per bar; clamp min height).
  5. **GEOMETRY** — a rotating polygon/triangle + star outline spinning slowly (rotate .EaseInOut
     or continuous), maybe stroke only.
  6. **FRAMES** — mini frame strip: small rects sliding like film frames / a moving blue square
     nod to hello-world with tiny "hello.blood" label.
  Each card has a mono-cond label at top-left inside (e.g. `01 / MOTION`, tracked 22 px, mist).
  Cards can subtly float/scale.
- 25.76 (beat 28): **"This film is a Blood program."** — Anton ~110 px bone centred near bottom
  (baseline ~1000) OR headline replaces top headline: at 25.76 the top headline crossfades to
  **"RENDERED BY BLOOD."** (Anton ~168 px, arterial -> bone gradient not needed; arterial with bone
  glow), while cards dim (alpha 0.25) behind and real code from `examples/launch/main.blood`
  streams vertically behind them (mono 24 px, frost, alpha 0.20, scrolling columns, clipped).
  Caption under headline at 27.60: **"This film is a Blood program."** (openmono-kinky-italic 40 px
  bone).
- 29.44 (beat 32): stats strip replaces caption: `one command  ·  1920x1080  ·  30 fps  ·  1380 frames`
  in openmono-cond 34 px tracked bone, with a thin rule; at 30.36 mono mist 28 px:
  `$ bframes render launch.main out/launch.mp4` (typewriter reveal). Everything fades to dark by 31.1
  except the Drop, which returns centre? (keep Drop motif somewhere: e.g. it was kept in card 3; fine.)
- Sound: full half-time groove: kick every beat, clap/snare on every 3rd beat, hats, bass pulses,
  arp lead; break at 28.6 (drop drums, pad + riser into Act IV).

### ACT IV — THE HAND (31.28 – 46.00 s, beats 34–50, frames 938–1380)

- 31.28 (beat 34): IMPACT 2. Dark again. The Drop is back at centre, larger (r 44 -> 70 px by 34.0),
  drips heavy, ECG pulse behind. Headline Anton ~170 px bone, centred, baseline ~300:
  **"It's written in Blood."** (31.28, scale 1.06->1.0 EaseOutExpo).
- 32.20–36.00: three mono italic lines fade in successively under it (each ~0.5 s apart, ~36 px, mist,
  centred): 
  "The rasteriser. The typography. The motion." / "The sound. The video pipeline." /
  "Every line of it."
  Then at 34.04 (beat 37): bone Anton ~84 px centred: **"The whole stack — in Blood."**
  (adjust wording to fit; keep lines short).
- 37.72 (beat 41): **dual launch end card** (the money shot). Clean layout on void, Drop glowing
  behind centre low or as a seal:
  - Top small cond tracked: `LAUNCHING TOGETHER` (or "OUT NOW") 
  - Left/centre hero: **"bframes"** in openmono-brand-700, ~210 px, bone, with the Drop as the dot
    or adjacent; under it mono italic ~34 px mist: **"fframes, but in Blood."** and tiny mono
    `~/Code/bframes` (or repo URL once known).
  - Divider hairline (wire).
  - Partner block (single const `PARTNER_LINE`, currently `"Blood, end to end."`), styled same
    scale (openmono-brand 700 ~140 px bone) with second line mono mist "the sibling launch".
    When the sibling session provides exact repo name/URL/tagline, only that block is patched.
  - Bottom cond tracked: `· BOTH REPOS OUT NOW ·` (or `LAUNCH DAY · DEC 2026`).
  Enters: items rise+fade staggered from 37.72 to 39.0 (EaseOutExpo), slight overshoot.
- 40.48 (beat 44): everything else dims; Anton huge ~200 px arterial/bone centred (baseline ~600):
  **"Make something that bleeds."** — enters 40.48 with 1.05->1.0 + fade; holds to 43.0.
- 42.32–46.00: fade all to black by 44.5 (EaseInOutCubic). The Drop pulses alone in the dark at
  centre until 45.0 (heartbeat glow on 43.24? beats 47=43.24, 48=44.16, 49=45.08), shrinking
  r -> 1.5 px and its glow dies by 45.3; final grain/vignette fade last 0.4 s to full black by
  46.0. Optionally tiny openmono-cond centred line at bottom during 43.0–44.5:
  `bframes · written in Blood` (mist, 22 px, tracked).
- Sound: impact 2 at 31.28, big warm pad (Dm add9), bells descending motif, sparse kick+heartbeat;
  at 37.72 warm confident chord + chime + soft boom (launch moment); 40.48 single deep sub + bell;
  heartbeat alone 42.3 -> 45.0 fading; final sub thump 45.08 -> tail to silence by 46.0.

## The score — pure Blood (`bframes.audio`), 46.0 s, 48 kHz stereo

Key D minor / D phrygian, mood: gothic, slow, confident, heavy low end, lots of air/reverb, no
cheese. Tempo grid: beat 0.92 s (65.2 BPM). Expected palette/arrangement (agent refines):
- Master: noise/room bed very low (-30 dB), deep sub drone D1/D2, reverb/delay on pad+arps/bells,
  soft limiter; integrated loudness pleasant (peak <= 0.97), fade-in 50 ms, fade-out 42.0 -> 46.0.
- Act I (0–9.2): heartbeat lub-dub every 0.92 s starting 0.00 (kick-like thump 55–120 Hz + softer
  second thump at +0.24 s), breathy wind; pad Dm enters 4.6 (slow attack); eerie single bell at
  5.52 (D6, quiet); sub swell.
- Act II (9.2–21.16): pad colours Dm -> Eb/D tension; hits (impact + short noise crash) on 9.20,
  11.04, 12.88, big impact on 14.72 ("JUST BLOOD": impact + low boom + bell); sparse bell/pluck
  arp 8th notes from 11.04 (D5 F5 A5 C6 A5 F5 D5 E5...); soft hats offbeat; heartbeat continues
  softly underneath; from 18.40: kick on every beat, building snare roll 20.24–21.16, riser.
- Act III (21.16–31.28): impact 21.16; full groove: kick on every beat (add ghost notes), clap/
  snare on beat indices 2 of each 4-beat bar? half-time backbeat: snare/clap on beats 23+2=25?
  (i.e. every 2nd beat? keep half-time: on beats 25, 29, 33 → 23.0? compute in code: beats where
  (k % 4) == 2 relative to Act III start beat 23: k=25 (23.00? 0.92*25=23.00), 29 (26.68),
  33 (30.36)). Hats 8ths/16ths; bass pulse on D2/D1 following kick; arp lead motif over Dm (and
  Eb tension at 28.6); 28.6–31.28 drums drop out -> pad + riser + arp tail.
- Act IV (31.28–46.0): impact 31.28; full warm pad D2 A2 D3 F3 A3 + E4 (add9), slow choir-like
  detune; bells motif descending (D6 C6 A5 F5 A5 D6...); half-time kick + heartbeat; 37.72
  launch chord (Dm add9 + chime + soft boom), 40.48 deep sub + bell (tagline), 42.32 onwards
  strips to heartbeat; final thump ~45.08; silence by 46.0.

### Voice — "proper voice, no AI slop", spooky narrator

Local TTS on this machine: `~/.local/bin/lfm3-say "text" out.wav` (LFM3 omni 2B on the Radeon GPU,
http://127.0.0.1:8086, voice env LFM3_VOICE default male; it runs a polish chain). The voice agent
owns generation + cinematic processing and delivers **processed narrator stems** (48 kHz, mono,
16-bit PCM WAV, leading silence trimmed to <= 15 ms, peak ~-3 dBFS, 0.3–0.6 s natural tail):
`assets/voice/v1.wav` ... `v8.wav` + `assets/voice/manifest.txt` with `name start_s dur_s` lines.
Cue times (start = when the line should begin sounding; film timeline seconds):

| stem | start | line (spoken) |
|---|---|---|
| v1 | 2.85 | Every frame begins as a single line. |
| v2a | 9.30 | No editor. |
| v2b | 11.14 | No timeline. |
| v2c | 12.98 | No after effects. |
| v2d | 14.82 | Just Blood. |
| v3 | 16.66 | Every frame is a tree. Every node — a shape. |
| v4 | 21.50 | This is B-frames. F-frames... rewritten in Blood. |
| v5 | 25.95 | A rasteriser. Typography. Motion. Sound. The whole stack — written in Blood. |
| v6 | 31.55 | No graphics card. No dependencies. One language, from the first pixel to the last heartbeat. |
| v7 | 37.90 | B-frames. Out now. Written in Blood. |
| v8 | 40.55 | Make something that bleeds. |

Rules: pronunciation matters more than spelling ("B-frames", "F-frames", "G P U" if used — avoid
abbreviations that mangle). If a line runs longer than its gap before the next cue, tighten the
wording (keep meaning) or gently time-compress (atempo <= 1.12). Voice treatment (cinematic, not
"assistant"): deeper/tighter (pitch down ~1–2 semitones via asetrate+atempo, high-pass ~70 Hz,
gentle low-shelf/chest, de-ess, light saturation, subtle plate-like tail ~1.2 s at low wet), so it
sits inside the score as a narrator, not a chatbot. v8 is the slowest/deepest; v2d can be drier and
close. Deliver also a whisper/double layer if it helps the spook (optional `v#_whisper.wav`, waste
not). Document every step in `assets/voice/README.md` (reproducible commands).

The score program (`examples/score/main.blood`, agent w2-sound) reads any stems present in
`assets/voice/` (v1..v8 + manifest), adds them into the mix at their cue start with ducking of the
pad/arp (−4 dB) and a touch of send reverb, and writes `out/launch_audio.wav` (score + voice; if no
stems are present it still writes the full instrumental to `out/launch_score.wav` and copies it to
`out/launch_audio.wav`). The film's final mp4 is muxed with `out/launch_audio.wav`.

## File ownership (wave 2, working directly in ~/Code/bframes — do not touch others' files)

- **w2-sound**: `bframes/audio.blood` (extend only: keep every existing public signature and test),
  `bframes/audio_tests.blood`, `examples/score/` (package `launch_score`, entry
  `launch_score.main`; writes `out/launch_score.wav` + `out/launch_audio.wav`), `docs/score.md`.
- **w2-film**: `examples/launch/` (package `launch`, entry `launch.main`; may add helper files in
  that folder), stills/QA in `work/launch/`, final `out/launch.mp4` via `bframes render`.
- **w2-voice**: `assets/voice/` (stems, manifest, README), `work/voice/` (takes, experiments).
- **w2-demos**: `examples/features/` (package `features`, entry `features.main`), `work/features/`,
  `out/features.mp4` + `out/features_poster.png`.
- **w2-qa**: `docs/QA.md`, `work/qa/` — adversarial QA + bug reports (no edits to source; report to
  main agent).

Never edit `workspace.blood`, `package.blood` files outside your ownership, `bframes/<other
modules>`, or `SPEC.md`. Build/render from repo root `~/Code/bframes` with `~/.local/bin/bloodw`
(or `./build/bframes render <entry> out.mp4 --workers N`; rebuild with
`~/.local/bin/bloodw build -o build/bframes bframes.cli.main` when you change cli/video).

## Commands that work today (verified)

```
cd ~/Code/bframes
~/.local/bin/bloodw check          # whole workspace
~/.local/bin/bloodw test           # 129 tests green
~/.local/bin/bloodw build -o build/bframes bframes.cli.main
~/.local/bin/bloodw build -o build/hello hello.main          # demo package (from workspace root)
./build/hello still 60 work/hello_60.ppm && ./build/bframes ppm2png work/hello_60.ppm work/hello_60.png
./build/bframes render hello.main out/hello.mp4 --workers 6  # build -> info -> parallel chunks -> concat -> ffmpeg
./build/bframes render launch.main out/launch.mp4 --workers 8 --audio out/launch_audio.wav
```
Stills for review: render `still`, convert with `./build/bframes ppm2png in.ppm out.png --scale 2`
(half size) and read the PNG/JPG with your image tool. Contact sheet: Python PIL in `work/` is fine
for QA only.

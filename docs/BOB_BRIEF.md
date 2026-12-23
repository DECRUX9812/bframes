# BOB — rebuilt in Blood · companion film brief (wave 3)

Companion to the flagship launch film (`out/launch.mp4`, "It's written in Blood."). Same launch,
same universe, same narrator, same beat grid: **0.92 s per beat**, D minor. The picture is **Bob**:
the 1.16 MB Rattle 3D modelling + path-tracing engine, ported end to end into Blood by the sibling
session (`~/projects/bob-blood`, repo `bob-blood`).

- Film: `out/bob.mp4` — 1920x1080, 30 fps, **27.6 s = 828 frames** (30 beats exactly).
- Score: `out/bob_score.wav` (instrumental) and `out/bob_audio.wav` (score + narrator stems if
  present) — 27.6 s, 48 kHz stereo PCM16, pure Blood (`bframes.audio`).
- Package: `examples/bobfilm/` (package `bobfilm`, entry `bobfilm.main`; workspace member).
  One binary serves as frame renderer (`bframes.video.run_cli` — raw/range/still/info) and as
  score generator: `./build/bobfilm score` writes the audio WAVs. Or a separate
  `examples/bobscore/` package if cleaner — both must be workspace members.

## Picture assets (already in repo)

`assets/bob/*.raw` = raw RGB24, no header, w*h*3 bytes + `assets/bob/bob_spec.txt` lines
`name w h file`:

| name | size | note |
|---|---|---|
| v8_engine | 640x480 | chrome V8 engine with red covers — hero |
| studio_product | 640x480 | chrome cylinder product render — hero |
| gear_train | 640x480 | gear train |
| teapot | 640x480 | classic teapot |
| acoustic_guitar | 640x480 | acoustic guitar |
| sneaker | 640x480 | sneaker |
| table_lamp | 640x480 | table lamp |
| night_skyline | 640x400 | night skyline |
| material_spheres | 640x360 | material spheres |

All are light-grey studio renders ~640 px wide. bframes has no image node: the bobfilm package
draws the picture itself by blitting the raw pixels into the canvas, then draws typography/overlays
as normal scene.Node on top. Allowed technique: `std.sys.Fs.read(path)` once at startup (cache the
raw Vec<u8> per image in a struct owned by the module or pass via globals? Blood has no globals
like that — read once in `main` and pass into draw? `draw(f)` signature for video.run_cli is
`(Frame) -> Node`, no context. Options: (a) read the raw file inside draw() per frame — reading
~1 MB × up to 9 = 9 MB per frame adds cost (~ few ms) but simple; (b) keep a mutable module-level
static — not idiomatic; (c) blit inside draw directly into canvas? draw returns Node only, it
cannot touch the canvas. So: draw() returns the overlay Node; the *plate* must be painted before
render.draw. `video.run_cli` always clears to black and calls render.draw(draw(f)) — no hook for
custom canvas painting. => bobfilm must NOT rely on run_cli unmodified; it needs its own tiny
frame loop: read args itself, for each frame create canvas, blit picture (cached raw bytes),
then `bframes.render.draw(mut c, draw_overlay(f), fonts)`, write raw frame / PPM, and provide the
score command. Keep `run_cli`-style CLI: `raw <out.raw> [start count]`, `still <frame> <out.ppm>`,
`info`, `score`, and `mp4 <out.mp4> [audio]` optional. `bframes render bobfilm.main out/bob.mp4
--workers 8 --audio out/bob_audio.wav` must work — it builds the entry, asks `info`, runs
`raw` chunks, concats raw, encodes. So implement the same `info`/`raw <out> [start count]`
contract. Check `bframes.video` for helpers you can reuse (plan_chunks, concat etc. not needed).
For frame reading: `std.sys.Fs.read(path) -> Vec<u8>`, `std.sys.Fs.read_exact_at(fd, at, len)`
exists for random access (open fd once, read 640*w*3-byte rows? simpler cache whole raw images —
9 MB total, fine). Cache at startup in main and pass `&[Picture]` down through your own render
function; draw overlay is a normal fn.
Blit: into `canvas.Canvas.px` (std.bytes.Bytes): build the full RGB24 frame into a `std.bytes.Bytes`
(must be exactly w*h*3, e.g. start from `canvas.new(w,h)` then `c.px.copy_from_slice(0, ...)`, or
write through `c.px.set(i, v)` / `copy_from_slice`), then `bframes.render.draw(mut c, overlay, fonts)`.
Scaling for push-ins / gallery framing: nearest or bilinear resample from source (sw×sh) to a
target rect (dw×dh, floating zoom/offset); add subtle darkening/vignette/edge treatment. Test
speed: 640x480 -> ~1150x860 blit per frame should stay well under ~40 ms.

## Look

Same palette/type/chrome as the flagship (read docs/LAUNCH_BRIEF.md "Visual identity" +
examples/launch/main.blood for helpers — you may copy small helper functions like col_*/txt/
anton/caps/glow/grain/vignette into the bobfilm package; do not import launch):
void #060308, coal #0f0a12, oxblood #4a0a12, blood #a30f1c, arterial #ff2a3c, ember #ff6b4a,
bone #efe6d8, mist #8a8794, ash #4a4552, wire #2a2029, frost #cfe3ff.
Fonts (assets/fonts): anton.bfont (display), openmono-brand-700.bfont (wordmark/numbers),
openmono-cond-500.bfont (tracked caps labels), openmono-kinky.bfont (code/mono),
openmono-kinky-italic.bfont (captions).
Spooky-gallery mood: the bright studio renders are "specimens" pinned in a dark room — framed in a
thin wire/bone border with generous dark margins (image ~ 1040–1180 px wide, centred or slightly
off-centre), top-left chrome `bob` + act label, bottom-left `FRAME nnnn · timecode`, small index
caption over/under each image (`01 / V8 ENGINE — modelled + path traced in Blood`), subtle grain +
vignette over everything, a red heartbeat glow accent, thin rules, corner ticks. Optional: the
Drop seal from the flagship as a small mark next to the "Bob" title.

## Cue sheet (27.6 s, 828 frames; beat k at 0.92k; all times on beats)

- **Act 1 — "Bob" (0.00–4.60 s, beats 0–5)**
  - void, grain, fog. big "Bob" wordmark (openmono-brand-700 or Anton; ~230 px bone) pops in at
    0.30 with EaseOutExpo (scale 1.06->1.0), small Drop seal / arterial glow beside it pulsing
    with the heartbeat (0.92 s).
  - under it at 1.10: italic mono mist 38 px: "a 1.16 MB 3D modeller + path tracer"
  - at 2.02: caps tracked: "REBUILT END TO END IN BLOOD" (bone/mist, tracking .26)
  - chrome: top-left `bob` (brand 26 px mist), top-right `01 / THE ENGINE`.
  - exit: fade/wipe by 4.60.
- **Act 2 — the renders (4.60–18.40 s, beats 5–20)**
  Each specimen: image blits in with a soft grow (zoom 1.06 -> 1.0 EaseOutCubic) + thin border
  draw-in; index caption + name arrive 0.15 s later; slow continuous push-in (zoom 1.0 -> 1.03
  EaseInOut) during the hold; quick 0.2 s crossfade / cut on the beat. Planned shots (≈1.72 s each,
  2 beats; you may retime to 2- or 3-beat slots as long as the act ends exactly at 18.40):
  - 4.60 v8_engine — "01 / V8 ENGINE"  · small note "primitives · booleans · bevels"
  - 6.32 studio_product — "02 / STUDIO PRODUCT" · "lathe · shell · chrome materials"
  - 8.04 gear_train — "03 / GEAR TRAIN" · "patterns · arrays · watertight solids"
  - 9.76 teapot — "04 / TEAPOT" · "subdivision surfaces"
  - 11.48 acoustic_guitar — "05 / ACOUSTIC GUITAR"
  - 13.20 sneaker — "06 / SNEAKER" · "organic forms, built from ops"
  - 14.92 table_lamp — "07 / TABLE LAMP"
  - 16.64 night_skyline (or material_spheres) — "08 / NIGHT SKYLINE" → act fades to dark by 18.40.
  Caption style: index in arterial condensed caps, name in bone Anton ~54–64 px, one-liner in
  italic mist 28 px. Keep the bright render from clashing with the dark UI: frame it with a border
  + slight dark gradient bars behind text zones if needed.
- **Act 3 — the claim (18.40–22.08 s, beats 20–24)**
  - 18.40: dark again. Anton ~150 px bone centred near y=330: "Bob, rebuilt in Blood."
    (1.06->1.0 EaseOutExpo). Under it (19.32) italic mist 40 px: "a 1.16 MB 3D modeller + path
    tracer, ported end to end." Then caps tracked row at 20.24 (3-4 chips or dot-separated):
    "GEOMETRY KERNEL · PRIMITIVES · CSG · BEVEL · SHELL · SUBDIVISION · PATH TRACER · GLB"
    drifting / typing in; at 21.00 a mono line frost: "no rewrite. a rebuild — in Blood."
  - Facts: keep a `const` block at top of the file for verified numbers if they arrive; for now
    only use the tagline + module list above (all verified from the sibling session's report).
- **Act 4 — end card (22.08–27.60 s, beats 24–30)**
  - 22.08: launch end card mirroring the flagship's: kicker caps "LAUNCHING TOGETHER"; hero "Bob"
    (brand ~200 px bone) + italic "Bob, rebuilt in Blood."; below hairline divider: partner block
    "bframes" (brand ~150 px bone) + "fframes, but in Blood." + sub italic "video, written in
    Blood."; bottom caps "· BOTH REPOS OUT NOW ·". Staggered rise+fade 22.08–23.5.
  - 24.84 (beat 27): tagline (smaller than flagship's to keep it a companion): Anton ~110 px
    arterial centred, single line: "Same engine. New blood." holds to 26.4 (or two lines).
  - 25.76–27.6: fade to void; small Drop seal pulsing at centre until 26.8; final fade to full
    black by 27.45; microline "bob · written in Blood" (optional) 25.9–26.9.
- Global: grain, vignette, chrome lines, flashes on the act cuts (18.40, 22.08), heartbeat pulse.

## Score (bframes.audio, 27.6 s, 48 kHz stereo, same D minor + 0.92 s beat grid)

Compose in `bobfilm` (or bobscore) with the same musical DNA as the flagship score
(`examples/score/main.blood` is the reference — read it): heartbeat thump every beat in Act 1 with
wind bed + dark pad and one eerie bell at 1.84; Act 2: mid-tempo half-time pulse — soft kick on
each beat, sparse claps, hats, plucked/bell arp in D minor, pad chords shifting per couple of
beats (Dm → Eb → Cm → Dm), subtle riser into 18.40; Act 3: impact at 18.40 + warm pad + bell motif
(D6 C6 A5 F5) with a confident sub; Act 4: launch chord at 22.08 (Dm add9 + chime + soft boom),
tagline sub+bell at 24.84, heartbeat thinning; final thump ~26.68; silence by 27.6. Use add_reverb,
add_delay, add_pad, add_bell, add_heartbeat, add_kick, add_hat, add_snare/add_clap, add_riser,
add_impact/add_boom, add_tone/add_sweep as needed. Peak <= 0.95, clean fades.

## Voice (companion narrator — same processed voice as flagship)

Optional stems (written by the voice agent into `assets/voice/` — auto-detect at score time; if
absent, write instrumental and copy to bob_audio.wav):
`bob1.wav` at **0.90 s** — "Bob. A three-D modeller and path tracer — rewritten in Blood."
`bob2.wav` at **18.60 s** — "One point one six megabytes. Rebuilt in Blood."
`bob3.wav` at **22.25 s** — "Bob, rebuilt in Blood."
Manifest: `assets/voice/manifest_bob.txt` with `name start_s dur_s`. Mixing: add_wav at start with
gain ~2.2 (like the flagship), duck the bed while voice active (reuse the approach in
examples/score/main.blood), whisper doubles ignored or -12 dB. Write out/bob_audio.wav; also copy
to out/bob_score.wav when no stems.

## Deliverables / ownership (w3-bobfilm)

- `examples/bobfilm/` (package `bobfilm`, entry `bobfilm.main`), workspace.blood updated by main
  to include it. May copy helper code from examples/launch/main.blood into your package.
- `out/bob.mp4` (1920x1080@30, 828 frames, 27.6 s, H.264 + AAC from out/bob_audio.wav),
  `out/bob_score.wav`, `out/bob_audio.wav`, `out/bob_poster.png`, `out/bob_contact.jpg`.
- `work/bob/REPORT.md` (structure, render stats, files, imperfections). QA stills in `work/bob/`.
- Commands: `~/.local/bin/bloodw build -o build/bobfilm bobfilm.main` (workspace root),
  `./build/bobfilm info|still <n> <out.ppm>|raw <out.raw> <start> <count>|score`,
  `./build/bobfilm score` → out/bob_score.wav + out/bob_audio.wav,
  `./build/bframes render bobfilm.main out/bob.mp4 --workers 8 --audio out/bob_audio.wav`.
- If the sibling session supplies updated renders or exact facts/URLs later, the main agent
  patches `assets/bob/bob_spec.txt` / constants and re-renders — keep constants at top.

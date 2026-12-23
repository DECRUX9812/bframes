# bframes

**fframes, but in Blood.** · `https://github.com/DECRUX9812/bframes`

A programmatic video framework — *video vibe coding* — written 100% in
[Blood](https://github.com/anomalyco/blood) (0.0.19), with no third-party packages, no GPU and no
external runtime. You describe a video as a pure function `Frame -> scene tree`; bframes
rasterises every frame itself in software and muxes raw RGB24 to H.264/AAC through `ffmpeg` (the
only external program, invoked from Blood).

It is the Blood answer to [`dmtrKovalenko/fframes`](https://github.com/dmtrKovalenko/fframes)
("video vibe coding framework that is actually fast"): every frame is a tree returned by a
function, timelines are values, and the whole thing renders fast enough to iterate on.

> **Launch film:** `out/launch.mp4` — *"It's written in Blood."* (46 s, 1920×1080, 30 fps,
> original score + narrator generated entirely in Blood). Read `docs/LAUNCH_BRIEF.md` for the
> full cue sheet.
>
> **New to Blood?** Start with [`docs/BEGINNER_GUIDE.md`](docs/BEGINNER_GUIDE.md) and the
> 54-second companion film `out/guide.mp4` (*"BLOOD in 54 seconds"* — rendered at 60 fps by
> this repo).

## What is in the box (all pure Blood)

| module | what it does |
|---|---|
| `bframes/color.blood` | RGBA colours (0..1, straight alpha), hex parser, mix, alpha |
| `bframes/geom.blood` | 2D affine transforms (`translate`, `scale`, `rotate`, `then`, `inverse`, `scale_factor`), `Align` |
| `bframes/canvas.blood` | RGB24 software rasteriser: anti-aliased rects, rounded rects, circles/ellipses, non-zero-winding polygons (concave, self-intersecting, holes), capsule-union strokes with round caps/joins, solid/linear/radial paints, nested AA clip stack, src-over blending, PPM writer |
| `bframes/text.blood` | SDF typography: loads `.bfont` atlases, `measure`, `line_height`, transform-aware AA `draw` (ANY rotation/scale/shear, baseline anchors, `Left`/`Center`/`Right`, tracking, multi-line) |
| `bframes/fontbake.blood` + `fontbake_ttf.blood` | **pure-Blood TrueType parser + SDF baker**: TTF → `.bfont` (reads `head/hhea/maxp/hmtx/cmap4/loca/glyf`, flattens quadratic contours, exact Euclidean distance transform, packs atlas). Bakes all five bundled fonts in ~0.74 s |
| `bframes/scene.blood` | declarative scene tree: `rect`, `round_rect`, `circle`, `ellipse`, `line`, `poly`, `path` (`Move/Line/Quad/Cubic/Close`), `text`, `group` + chainable modifiers (`fill`, `stroke`, `opacity`, `at`, `moved`, `rotated`, `scaled`, `with_font`, `aligned`, `tracked`, `clipped`, `rounded`) |
| `bframes/render.blood` | walks the tree: hierarchical transforms, cumulative alpha, clips (AABB in canvas space), recursive shape flattening, gradients transformed into canvas space, text via `bframes.text` |
| `bframes/easing.blood` | 23 easings (Penner families + Smooth/Hold) and `cubic_bezier` (Newton + bisection) |
| `bframes/anim.blood` | `Frame`, keyframe `Track` / `ColorTrack` (arrival easing, sorted, duplicates win), `lerp`, `tween`, `pulse`, `stagger` |
| `bframes/audio.blood` | from-scratch synth: oscillators (sine/square/saw/triangle/noise), ADSR envelopes, pans, `add_chord`, `add_sweep`, `add_kick`, `add_snare`, `add_clap`, `add_hat`, `add_bell`, `add_pad`, `add_impact`, `add_riser`, reverb, ping-pong delay, WAV read + stem mixing, 16-bit stereo WAV writer with soft limiting |
| `bframes/video.blood` | frame loop (`render_range`, `render_raw`, `still_ppm`, `run_cli`), chunk planning, chunk concat, ffmpeg argv builder, `encode_mp4` via `std.sys.Process` |
| `bframes/cli.blood` | the `bframes` command: `render <entry> out.mp4 --workers N [--audio]`, `render-parallel`, `encode`, `ppm2png`, `bake-font`, `info` |
| `tools/ppm2png.blood` | pure-Blood P6 → PNG encoder (CRC32, Adler32, stored DEFLATE, nearest scaling) |

Public API signatures live in the headers of each module; `docs/`:
[`docs/bfont.md`](docs/bfont.md) (binary font format), [`docs/video.md`](docs/video.md)
(pipeline + CLI), [`docs/score.md`](docs/score.md) (score + voice mix),
[`docs/QA.md`](docs/QA.md) (adversarial QA), [`docs/LAUNCH_BRIEF.md`](docs/LAUNCH_BRIEF.md)
(flagship launch cue sheet), [`docs/BOB_BRIEF.md`](docs/BOB_BRIEF.md) (companion film cue sheet).

## Hello world (the fframes example, in Blood)

`examples/hello/main.blood` — a 200×200 blue square travels on a timeline while a line of text
prints the frame index and time. 1920×1080, 30 fps, 10 s:

```blood
fn draw(f: bframes.anim.Frame) -> bframes.scene.Node {
    let t = f.seconds()
    let tx = bframes.anim.track([
        bframes.anim.key(0.0, 0.0, .Linear), bframes.anim.key(2.0, 200.0, .Linear),
        bframes.anim.key(6.0, 750.0, .Linear), bframes.anim.key(10.0, 1310.0, .Linear),
    ]).value(t)
    let square = bframes.scene.rect(400.0, 400.0, 200.0, 200.0, bframes.color.rgb(0, 0, 255)).moved(tx, ty)
    let label = bframes.scene.text(100.0, 440.0, "This frame index: ${f.index}, second: ...", 74.0, bframes.color.hex("#3b5563"))
    bframes.scene.group([
        bframes.scene.rect(0.0, 0.0, 1920.0, 1080.0, bframes.color.white()),
        square, label,
    ])
}

pub fn main() -> u8 {
    provide { std.sys.Host } {
        try { bframes.video.run_cli(spec(), ["assets/fonts/openmono-kinky.bfont"], draw, "hello")?; 0 }
        catch { std.sys.IoError { .. } => 1 }
    }
}
```

Everything else is the same shape: pure functions from time to a scene tree, with easing curves,
gradients, typography, clips, synthesized sound.

## Quick start

Needs Blood 0.0.19 with Clang 21 (this machine: `~/.local/bin/bloodw` wraps the toolchain env) and
`ffmpeg` for encoding. From the repo root:

```sh
~/.local/bin/bloodw check                    # whole workspace
~/.local/bin/bloodw test                     # entire test suite (unit + pixel + host tests)
~/.local/bin/bloodw build -o build/bframes bframes.cli.main

# 1) hello world — 1080p, 300 frames
./build/bframes render hello.main out/hello.mp4 --workers 6

# 2) the launch film — 46 s, 1380 frames, with score + narrator
./build/bframes render launch.main out/launch.mp4 --workers 8 --audio out/launch_audio.wav

# 3) the features film — 24 s, audio-reactive motion study
~/.local/bin/bloodw build -o build/features features.main
./build/features score out/features_score.wav
./build/bframes render features.main out/features.mp4 --workers 8 --audio out/features_score.wav --skip-build

# 4) the beginner guide — 54.5 s, 60 fps, score + narrator
~/.local/bin/bloodw build -o build/guide_score guide_score.main
./build/guide_score                        # out/guide_score.wav + out/guide_audio.wav
./build/bframes render guide.main out/guide.mp4 --workers 9 --audio out/guide_audio.wav

# stills / posters / helpers
./build/launch still 470 work/f470.ppm
./build/bframes ppm2png work/f470.ppm out/poster.png --scale 1
~/.local/bin/bloodw build -o build/fontbake bframes.fontbake.main
./build/fontbake --all assets/fonts                # pure-Blood TTF -> SDF for all five fonts
./build/fontbake assets/fonts/anton.ttf /tmp/anton.bfont anton
./build/bframes info
```

A video is a workspace member package (see `examples/hello/package.blood`): its own `package.blood`
with `deps: [Dep { name: "bframes", source: .Path { path: "../.." } }]` and an entry such as
`hello.main`. Build any entry with `~/.local/bin/bloodw build -o build/<name> <entry>` (from the
workspace root), then `./build/bframes render <entry> out.mp4 --workers N [--audio a.wav]`.
`bframes render` builds the entry, reads its spec via `info`, renders frame chunks concurrently
with `std.sys.run_batch`, concatenates the raw RGB24 chunks, and encodes with ffmpeg — all driven
from Blood; the same pipeline can be called directly: `render_range`, `still_ppm`, `encode_mp4`.

## Films in this repo

| film | entry | output | notes |
|---|---|---|---|
| **It's written in Blood.** | `launch.main` → `examples/launch/` | `out/launch.mp4` (46 s, 1920×1080@30) | launch film: the Drop, ECG pulse, "NO EDITOR. NO TIMELINE. NO AFTER EFFECTS. JUST BLOOD.", capability cards, *RENDERED BY BLOOD.*, dual-launch end card with **Bob, rebuilt in Blood.**, tagline *"Make something that bleeds."*; score `out/launch_score.wav` + narrator stems in `assets/voice/` mixed into `out/launch_audio.wav` |
| **bframes — features** | `features.main` → `examples/features/` | `out/features.mp4` (24 s, 1920×1080@30) | typography, easing curves, geometry compositing, audio-reactive bars, end card — own synthesized soundtrack (120 BPM D minor) |
| **hello** (fframes port) | `hello.main` → `examples/hello/` | `out/hello.mp4` (10 s, 1920×1080@30) | faithful port of the fframes hello-world example |
| **Bob — rebuilt in Blood** | `bobfilm.main` → `examples/bobfilm/` | `out/bob.mp4` (27.6 s, 1920×1080@30) | companion launch film: the sibling `bob-blood` project's Blood-rendered, path-traced models (V8 engine, studio product, gear train, teapot, guitar, sneaker, lamp, skyline, material spheres) framed in a dark gallery, with its own Blood score + narrator |
| **BLOOD in 54 seconds** | `guide.main` → `examples/guide/` | `out/guide.mp4` (54.5 s, 1920×1080@60) | beginner guide film: terminal hook, "A systems language", hello world + exit code, types, errors as values (`?` / catch), `needs`/`fails` signatures, borrow/`mut`/`move`, `blood new app` → run, end card; own 120 BPM score (`out/guide_score.wav`) + 9 narrator stems (`assets/voice_guide/`) -> `out/guide_audio.wav`; companion text in `docs/BEGINNER_GUIDE.md` |

Posters / contact sheets: `out/launch_poster.png`, `out/launch_poster_just_blood.jpg`,
`out/launch_poster_endcard.jpg`, `out/launch_contact.jpg`, `out/features_poster.png`,
`out/features_contact.jpg`.

## Typography

Five fonts ship pre-baked in `assets/fonts/*.bfont` (Anton display, OpenMono Kinky regular +
italic, OpenMono Condensed, OpenMono Brand) alongside their TTFs. The baker is a Blood program
(`bframes.fontbake`): it parses TrueType directly, rasterises each glyph, converts to a signed
distance field and packs the atlas documented in `docs/bfont.md`. At render time the SDF is
sampled bilinearly per pixel under the inverse affine transform, so text stays crisp and
anti-aliased at any size and under rotation/scale/shear.

## Sound

`bframes.audio` synthesises the whole score from scratch (no samples): oscillators, envelopes,
drums, pads, bells, risers, impacts, reverb/delay, ducked voice-stem mixing, 16-bit stereo WAV.
The launch score is 46 s in D minor on a 0.92 s heartbeat grid; the narrator stems were generated
once with the machine's local TTS model and processed (pitch/EQ/saturation/space) per
`assets/voice/README.md`, then mixed by Blood.

## Performance (this machine: 10 cores, no GPU)

- hello 1080p × 300 frames: **render 1.84 s** on 6 workers (163 fps), total 8.05 s incl. encode.
- launch film 1080p × 1380 frames: render ~103 s on 8 workers (13.4 fps, heavy gradients/glows),
  concat 190 s, encode 52 s → 350 s total, 7.3 MB mp4.
- canvas (1280×720, release): full-frame opaque rect 3.2 ms, translucent rect ~9 ms, polygon quad
  ~14 ms, 200 rounded rects 10.9 ms; typography title card ~3.4 ms/frame.
- audio: 30 s stereo @ 44.1 kHz full arrangement synthesised + written in ~0.27 s.

## Tests and robustness

`~/.local/bin/bloodw test` runs the whole workspace suite (canvas geometry/coverage, oracle
comparisons against analytic areas, SDF text ink/coverage/rotation, renderer pixel tests including
degenerate inputs, easing/anim, audio header/clipping/determinism, video/CLI host tests).
An adversarial QA pass (NaN/inf/negative/degenerate geometry, corrupt font files, hostile CLI
arguments, oversized specs) is documented in [`docs/QA.md`](docs/QA.md); public API functions are
written to fail safely (error results or no-ops) rather than trap.

## Known limitations

- Software rasteriser: sRGB-space blending, no gamma-correct compositing; group opacity is
  per-primitive (not isolated buffers); clips are rectangular (AABB of transformed clip).
- Text fills are solid colours (a gradient paint on text falls back to the gradient's `from`
  colour); TrueType baker handles simple glyphs (composite glyphs are skipped; accented glyphs
  that are simple outlines bake fine).
- `ffmpeg` is required for mp4 encoding (H.264/AAC); raw frame output and PNG stills are pure
  Blood. Everything that computes pixels or audio is Blood.

## Credits

Inspired by [fframes](https://github.com/dmtrKovalenko/fframes) by Dmitriy Kovalenko.
Built in [Blood](https://github.com/anomalyco/blood) 0.0.19.

**Companion launch — [Bob, rebuilt in Blood](https://github.com/DECRUX9812/bob-blood)**
(`bob-blood`): the 1.16 MB 3D modelling + path-tracing engine for AI agents ported end to end
into Blood — 20 modules, 30,708 lines of Blood, 1.72 MB binary; 32/32 benchmark parts identical
to the original, STL/OBJ byte-identical, render diff 0.008/255. Its Blood-rendered pictures
are the shots of `out/bob.mp4`.

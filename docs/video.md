# bframes video pipeline

`bframes` turns a Blood scene tree into an H.264 MP4. Everything in the pipeline is
**pure Blood** (only `std`); the single external program bframes runs is the system
`ffmpeg` (spawned with `std.sys.Process`). The renderer never links a graphics library:
every frame is rasterised in software to an RGB24 buffer and written as raw bytes.

```
draw(Frame) -> scene.Node  --bframes.render.draw-->  Canvas (RGB24)
      --bframes.video.render_range-->  raw RGB24 bytes (w*h*3 per frame)
      --bframes.video.encode_mp4-->  ffmpeg (libx264 / AAC)  -->  MP4
```

## 1. Video modules

A video is a Blood module whose `draw(f: bframes.anim.Frame) -> bframes.scene.Node`
returns the scene for frame `f` (`f.index`, `f.fps`, `f.total`, `f.norm()`, `f.seconds()`).
Its `main` forwards to `bframes.video.run_cli`, so the built binary itself is the frame
renderer:

```blood
namespace bframes.examples.hello

fn draw(f: bframes.anim.Frame) -> bframes.scene.Node {
    let t = f.norm()
    bframes.scene.rect(24.0 + t * 200.0, 40.0, 56.0, 56.0, bframes.color.hex("#2f6bff"))
}

pub fn main() -> u8 {
    provide { std.sys.Host } {
        try {
            bframes.video.run_cli(bframes.video.spec(320, 180, 30, 30), [], draw, "hello")?
            0
        } catch { std.sys.IoError { .. } => 1 }
    }
}
```

* `bframes.video.spec(width, height, fps, frames)` builds a `Spec`. `.seconds()` gives
  the duration; `.frame(i)` builds the `anim.Frame` passed to `draw`.
* `font_paths` (e.g. `["assets/fonts/anton.bfont"]`) are loaded with
  `bframes.text.load` on every render and passed to `bframes.render.draw`.
* Per-video CLI (`run_cli`, args are the first user argument onwards, i.e. `Env.arg(0)`):

  | command | behaviour |
  |---|---|
  | `info` | prints `<width> <height> <fps> <frames>\n` on stdout, exits 0 |
  | `raw <out.raw>` | renders frames `[0, frames)` to `out.raw`, raw RGB24 |
  | `raw <out.raw> <start> <count>` | renders frames `[start, min(start+count, frames))`; indices past the end are skipped, so a range wholly past the end leaves a 0-byte file |
  | `still <frame_index> <out.ppm>` | renders one frame (index clamped to the last frame) as binary PPM `P6\n<w> <h>\n255\n` + RGB |
  | anything else / nothing | prints the usage block to stderr and fails with `IoError` (the `main` above exits 1) |

  Nothing traps. Invalid numbers, missing paths and I/O failures print a clear message
  to stderr; a bad start/count never writes a partial file.

* Rendering semantics per frame: the canvas is filled black, `draw(spec.frame(i))`
  builds the tree, `bframes.render.draw(mut canvas, root, fonts)` rasterises it, and
  the canvas bytes are appended to the output file descriptor with one `write_all` per
  frame (no whole-video buffer in memory; a 1280x720x300 film streams at ~830 MB total
  with O(1) extra memory).
* `render_raw(out, spec, fonts, draw)` = `render_range(out, spec, fonts, draw, 0, frames)`.
* `still_ppm(...)` writes `P6\n<w> <h>\n255\n` followed by the same RGB bytes the raw
  stream would contain for that frame.
* Extra `bframes.video` helpers: `Spec.count(start, count)` (number of frames actually
  rendered), `clamped_frame(spec, i)`, `usage_text(program)`.

## 2. Building a video binary

```sh
# from the directory holding package.blood
~/.local/bin/bloodw build -o build/hello bframes.examples.hello.main
```

Build with the entry that `package.blood` declares as `entry:` (single-entry manifest) —
Blood only lets a *program root* wire `std.sys.Host`. The `bframes` CLI itself is built
the same way:

```sh
~/.local/bin/bloodw build -o build/bframes bframes.cli.main
# or run without building:
~/.local/bin/bloodw run bframes.cli.main -- render bframes.examples.hello.main out/hello.mp4
```

## 3. The `bframes` command

`bframes` (namespace `bframes.cli`, entry `bframes.cli.main`) is help *and* the
orchestrator. All commands are pure Blood; `encode` / `render` call `ffmpeg` only.

```
bframes help | info | version
bframes encode <in.raw> <out.mp4> --width W --height H --fps F
               [--audio a.wav] [--crf 18] [--preset medium]
bframes render <entry> [out.mp4] [--workers N] [--audio a.wav] [--crf 18]
               [--preset medium] [--keep] [--skip-build] [--name NAME]
bframes render-parallel <entry> [out.mp4] ...     (same as render, default --workers 4)
bframes ppm2png <in.ppm> [out.png] [--scale N]
```

* `bframes` / `help` / `info` print the branded banner and the full reference; `version`
  prints `bframes 0.1.0`. Unknown commands print a message + help to stderr, exit 1.
* `bframes encode`: validates that `<in.raw>` exists, is non-empty and is an exact
  multiple of `W*H*3`, that `W,H,FPS > 0`, `--crf` is in 0..51, the optional audio file
  exists; runs ffmpeg; prints the spec, elapsed time, encode fps and output size.
  Bad args print usage and exit 1. FFmpeg's full argv is built by
  `bframes.video.ffmpeg_argv`:
  `ffmpeg -y -hide_banner -loglevel error -nostdin -f rawvideo -pix_fmt rgb24 -s WxH
  -r FPS -i raw [-i audio.wav] -c:v libx264 -preset P -crf N -pix_fmt yuv420p
  [-vf pad=ceil(iw/2)*2:ceil(ih/2)*2] -movflags +faststart [-c:a aac -b:a 192k -shortest] out.mp4`
* `bframes render <entry> [out.mp4]` is the whole pipeline in one command:
  1. builds `build/<name>` with `bloodw build -o build/<name> <entry>` (skip with
     `--skip-build`); `<name>` is the module segment of the entry
     (`bframes.examples.hello.main` → `hello`; override with `--name`).
  2. runs `build/<name> info` to read `W H FPS FRAMES`.
  3. splits the frames into contiguous chunks with `bframes.video.plan_chunks(frames,
     workers)` (first `frames % workers` chunks get one extra frame) and runs
     `<bin> raw work/<name>_chunk<k>.raw <start> <count>` for every chunk **in
     parallel** with `std.sys.run_batch` (one worker per chunk).
  4. verifies every chunk has exactly `count * W * H * 3` bytes and concatenates them in
     order to `work/<name>.raw` (`bframes.video.concat_files`, streamed in 4 MiB blocks).
  5. encodes to the MP4 with `bframes.video.encode_mp4` (CRF 18, preset `medium`,
     optional `--audio` muxed AAC and trimmed to the video).
  6. removes chunks and the concatenated raw unless `--keep`.
  7. prints a report: build time, spec, render wall time + fps + per-chunk ms, concat
     time/size, encode time + fps, total, output size.

  Default output: `out/<name>.mp4`. On failure the intermediates are kept for
  inspection; bad arguments (workers 0, crf > 51, bad name, missing audio, missing
  binary with `--skip-build`, …) print the reason + usage and exit 1 without building.
* `bframes ppm2png <in.ppm> [out.png] [--scale N]` turns a `still` PPM into PNG using
  `tools/ppm2png.blood` (pure Blood: CRC-32, Adler-32 and a stored-DEFLATE zlib stream,
  no zlib dependency). PNGs are larger than a compressed PNG but pixel-exact and
  readable everywhere. `--scale N` (1..16) nearest-neighbour upscales for inspection.
  Default output replaces a `.ppm` suffix with `.png`.

### Environment

* `ffmpeg` must be on `PATH` (the program is spawned as `ffmpeg` via `std.sys.command`).
* `BLOODW` overrides the bloodw path for `render` (default `~/.local/bin/bloodw`,
  falling back to `bloodw` on `PATH` when `HOME` is unset).
* `work/`, `build/` and the output's parent directory are created automatically.

## 4. tools/ppm2png.blood

`tools/ppm2png.blood` is the pure-Blood image library behind `bframes ppm2png`
(no `main`: the package manifest has a single program root, `bframes.cli.main`). Its
public API: `parse_ppm(data) -> PpmImage fails PpmError`, `scale_nearest(img, k)`,
`encode_png(img) -> Vec<u8>`, `zlib_stored(data) -> Vec<u8>`, `crc32(bytes) -> u32`,
`adler32(bytes) -> u32`. Limits: P6 only, maxval 255, width/height >= 1, non-truncated
raster; errors are returned as `PpmError` messages (never traps).

## 5. Robustness notes

* Zero size guards: `spec(0, 0, ...)` renders 0 bytes per frame; `render_range` skips
  everything when width or height is 0; `raw_frame_size` returns `None` on 0 or
  multiplication overflow; `encode_mp4` rejects 0 dimensions/fps and non-multiple raw
  sizes before spawning ffmpeg.
* `Spec.seconds()` returns 0.0 for fps 0; `Spec.count` never overflows (`start >= frames`
  → 0; count clamped to `frames - start`).
* The per-video CLI exits non-zero on bad arguments (usage on stderr); the `bframes`
  CLI exits 1 on every error path. No public function traps on bad input.
* Odd dimensions: H.264 yuv420p requires even sizes, so `ffmpeg_argv` adds
  `pad=ceil(iw/2)*2:ceil(ih/2)*2`; the output is padded up to the next even size.
* Memory: frames stream straight to disk; concat streams 4 MiB blocks; only chunk
  metadata lives in memory.

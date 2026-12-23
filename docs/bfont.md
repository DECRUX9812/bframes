# .bfont — SDF font atlases for `bframes.text`

`bfont` is the typography format of bframes: a single-file signed-distance-field
(SDF) atlas baked ahead of time from a TrueType font, loaded and rasterised by
pure Blood (`bframes/text.blood`). Rendering never touches the original TTF, no
FreeType or rasteriser dependency is needed, and because every pixel samples a
distance field through inverse(transform), glyphs stay crisp at any size and
under any affine transform (rotation, scale, shear).

Everything in this document is implemented twice in Blood:
- **baker**: `bframes/fontbake.blood` (SDF, format writer, CLI) and
  `bframes/fontbake_ttf.blood` (TrueType parser);
- **reader / renderer**: `bframes/text.blood`.

A Python implementation of the same format lives in `work/ref_bake_font.py`
only as a QA reference oracle; it is not shipped and nothing depends on it.

## Shipped fonts

Baked from the TTFs in `assets/fonts/` by the Blood baker (fixed output names):

| TTF | `.bfont` | family name stored | glyphs | composite skipped | missing | bytes | bake time |
|---|---|---|---:|---:|---:|---:|---:|
| `anton.ttf` | `anton.bfont` | `anton` | 149 | 57 | 7 | 174,885 | 98 ms |
| `openmono-kinky-400.ttf` | `openmono-kinky.bfont` | `openmono-kinky` | 213 | 0 | 0 | 255,037 | 162 ms |
| `openmono-kinky-400i.ttf` | `openmono-kinky-italic.bfont` | `openmono-kinky-italic` | 213 | 0 | 0 | 285,416 | 223 ms |
| `openmono-cond-500.ttf` | `openmono-cond.bfont` | `openmono-cond` | 102 | 0 | 111 | 107,682 | 76 ms |
| `openmono-brand-700.ttf` | `openmono-brand.bfont` | `openmono-brand` | 213 | 0 | 0 | 255,877 | 178 ms |

All five fonts bake in ~0.74 s total on this machine (native dev build).

Font metrics (in em, from `head`/`hhea`):

| `.bfont` | ascent | descent | line_gap | line height |
|---|---:|---:|---:|---:|
| `anton.bfont` | 1.176270 | 0.329102 | 0.000000 | 1.505371 em |
| `openmono-*.bfont` | 0.965000 | 0.220000 | 0.065000 | 1.250000 em |

`anton.ttf` stores its 57 composite glyphs (accented letters built from
components) as composite outlines; the baker only handles simple glyphs, so
those are skipped and the atlas has 149 glyphs (ASCII, punctuation, and
non-composite extras). Unknown codepoints therefore fall back to `?` in Anton.
`openmono-cond-500.ttf` only maps 102 of the 213 requested codepoints (the font
itself lacks quotes, dashes, arrows, Latin-1 letters…, which are reported as
missing); those codepoints fall back to `?` unless the atlas has no `?` at all
(never the case here).

## Codepoint set baked

Requested (in sorted order, only those present in the TTF `cmap` format 4 and
available as simple glyphs are stored):

- ASCII 32–126 (95 codepoints, space included);
- Latin-1 161–255 (accented letters, `° × · £ © ®`, etc.);
- typographic extras: `‐ ‑ ‒ – — ―` (U+2010–2015), `‘ ’ ‚` (2018–201A),
  `“ ” „` (201C–201E), `•` (2022), `…` (2026), `‰` (2030), `‹ ›` (2039–203A),
  `€` (20AC), `™` (2122), `← ↑ → ↓` (2190–2193).

Space-like glyphs are stored with `gw = gh = 0` and only an advance. Missing
codepoints are simply absent from the glyph table; the reader renders them as
the fallback codepoint recorded in the header (usually `?` = 63) if the atlas
has it, otherwise skips them without advancing.

## Baker

The baker is pure Blood and is built as the `bframes.fontbake.main` entry:

```sh
bloodw build -o build/fontbake bframes.fontbake.main
./build/fontbake assets/fonts/anton.ttf assets/fonts/anton.bfont anton
./build/fontbake assets/fonts/openmono-kinky-400.ttf assets/fonts/openmono-kinky.bfont
./build/fontbake --all assets/fonts        # bakes the five shipped .bfont files
./build/fontbake --help
```

- `bake(path_ttf, path_out, name)` / `bake_report(...) -> BakeReport` are public
  Blood functions in `bframes.fontbake` (`needs { std.sys.Fs }`,
  `fails { std.sys.IoError }`). `name` is stored in the file as its UTF-8 family
  name; `bake` returns the glyph count, `bake_report` also returns the skipped
  counts and byte sizes.
- The CLI prints one line per font with glyph count, skipped composite / missing
  / invalid counts, SDF bytes, total bytes and elapsed milliseconds. It exits
  `2` with usage on bad arguments, `1` (with a message on stderr) on I/O or
  invalid-font errors, `0` on success.
- If `name` is omitted on the single-font form, it is the output file's base
  name without `.bfont`.

What the TrueType parser (`bframes/fontbake_ttf.blood`) reads: sfnt offset
table (`0x00010000` / `true`), `head` (unitsPerEm, indexToLocFormat), `hhea`
(ascender, descender, lineGap, numberOfHMetrics), `maxp` (numGlyphs), `hmtx`
(advance widths), `cmap` format 4 (BMP char → glyph id), `loca` (short and long)
and `glyf` simple glyphs (contours, flags with repeat and short x/y deltas,
implied on-curve points, instructions skipped). All reads are bounds-checked;
corrupt data yields an invalid outline or an `IoError` in `bake`, never a trap.
Composite glyphs (`numberOfContours < 0`) are reported as `composite` and
skipped. Kerning (`GPOS`/`kern`) and hinting are not applied.

How the SDF is computed (`bframes.fontbake.sdf_glyph`):

1. Each glyph's quadratic TrueType contours are flattened into line segments
   in em units (y up, baseline y = 0), with adaptive subdivision tolerance
   `0.0002 em` (per-curve step count `ceil(sqrt(deviation / tol))`, capped at 64).
2. `exposed_segments` removes contour pieces that are hidden inside another
   same-winding contour: segments are split at crossings with other segments,
   then each piece is kept only if the nonzero winding number is `0` on one of
   its two sides. This makes overlapping contours (an accent drawn over a base,
   `ç`'s cedilla over `c`, `™`, …) behave as their union instead of leaving an
   internal distance-field seam.
3. For every SDF grid sample the signed distance is evaluated by brute force:
   the Euclidean distance to the nearest exposed segment, signed positive when
   `winding_at(original_segments, x, y) != 0`. The distance is clamped to
   `±sdf_clamp` (`±0.25 em`) and quantised to `u8` with `128 = edge`.

This is exact distance to the vector outline apart from quantisation
(`0.25 / 127 ≈ 0.00197 em` per step) and the flattening tolerance.

## Binary format (version 1, little-endian)

All fixed-point metric fields are signed 32-bit `i32` in **micro-em**
(`value * 1 000 000`, so `1.0 em = 1 000 000`). All coordinates use the font
space: x to the right, **y up**, origin at the pen position on the baseline.
Glyph records are sorted by strictly increasing `cp`.

### Header — 64 bytes at offset 0

| offset | size | type | field | meaning |
|---:|---:|---|---|---|
| 0 | 8 | `[u8]` | magic | `"BFONT1\0\0"` = `42 46 4F 4E 54 31 00 00` |
| 8 | 4 | `u32` | version | `1` |
| 12 | 4 | `u32` | header_size | `64` |
| 16 | 4 | `u32` | glyph_count | number of 48-byte glyph records |
| 20 | 4 | `u32` | ref_px | SDF grid resolution, pixels per em (`48`) |
| 24 | 4 | `i32` | sdf_clamp | clamped distance limit in micro-em (`250000` = 0.25 em) |
| 28 | 4 | `i32` | ascent | ascender in micro-em, positive, y up |
| 32 | 4 | `i32` | descent | descender in micro-em, **positive** (distance below baseline) |
| 36 | 4 | `i32` | line_gap | hhea lineGap in micro-em (may be negative) |
| 40 | 4 | `u32` | fallback_cp | fallback Unicode codepoint (`63` = `?`, `0` = none) |
| 44 | 4 | `u32` | record_size | `48` |
| 48 | 4 | `u32` | data_start | file offset of the first SDF grid byte = `64 + glyph_count * 48` |
| 52 | 4 | `u32` | total_size | total file length in bytes |
| 56 | 4 | `u32` | name_off | file offset of the UTF-8 family name |
| 60 | 4 | `u32` | name_len | family name length in bytes (may be 0) |

Line height in em is `ascent + descent + line_gap`.

### Glyph records — `glyph_count` × 48 bytes, starting at offset 64

| offset | size | type | field | meaning |
|---:|---:|---|---|---|
| 0 | 4 | `u32` | cp | Unicode codepoint |
| 4 | 4 | `i32` | advance | horizontal advance in micro-em |
| 8 | 4 | `i32` | ink_x0 | ink bounding box left (micro-em) |
| 12 | 4 | `i32` | ink_y0 | ink bounding box bottom (micro-em, y up) |
| 16 | 4 | `i32` | ink_x1 | ink bounding box right (micro-em) |
| 20 | 4 | `i32` | ink_y1 | ink bounding box top (micro-em, y up) |
| 24 | 4 | `i32` | sdf_x0 | SDF grid rectangle left edge (micro-em) |
| 28 | 4 | `i32` | sdf_top | SDF grid rectangle top edge (micro-em, y up) |
| 32 | 4 | `u32` | gw | SDF grid width in pixels (`0` for empty glyphs) |
| 36 | 4 | `u32` | gh | SDF grid height in pixels (`0` for empty glyphs) |
| 40 | 4 | `u32` | sdf_off | byte offset of the grid from `data_start` |
| 44 | 4 | `u32` | reserved | `0` |

The ink bbox is `(0,0,0,0)` and `gw = gh = 0` for whitespace glyphs (they only
contribute their `advance`). `sdf_off` is unspecified (`0`) for empty glyphs.

### SDF blob and name

- At `data_start`: for each glyph in record order, `gw * gh` bytes row-major,
  **top row first**:
  `byte = clamp(round(128 + clamp(d, -clamp, +clamp) * 127 / clamp), 0, 255)`
  where `d` is the signed distance in em, positive inside the glyph. `128` is
  the outline edge, `255` is deep inside, `0` is far outside.
- At `name_off`: `name_len` bytes of UTF-8 family name (no terminator).
  `total_size = name_off + name_len`. The grid of a glyph must lie inside
  `[data_start, name_off)`.

The SDF grid rectangle covers the ink bbox expanded by `0.08 em` (`PAD_EM`) on
every side; grid dimensions are `ceil(width_em * ref_px)`. Grid sample
`(i, j)` (column `i`, row `j` from the top) sits at em coordinates

```
gx = sdf_x0 + (i + 0.5) / ref_px
gy = sdf_top - (j + 0.5) / ref_px
```

To sample the field at an em point `(gx, gy)`:

```
fx = (gx - sdf_x0) * ref_px - 0.5        // grid column coordinate
fy = (sdf_top - gy) * ref_px - 0.5       // grid row coordinate
```

Clamp `fx` to `[0, gw-1]`, `fy` to `[0, gh-1]`, bilinearly interpolate the
four surrounding `u8` values, then decode `d_em = (v - 128) * clamp / 127`.

## Reader and renderer (`bframes/text.blood`)

```blood
pub struct Glyph { cp, advance, ink_x0, ink_y0, ink_x1, ink_y1,
                   sdf_x0, sdf_top, gw, gh, data_off }
pub struct Font  { name, ascent, descent, line_gap, ref_px, clamp,
                   fallback_cp, raw, glyphs }

pub fn load(path: str) -> Font needs { std.sys.Fs } fails { std.sys.IoError }
pub fn line_height(f: Font, size: f64) -> f64
pub fn measure(f: Font, s: str, size: f64, tracking: f64) -> f64
pub fn draw(mut c: bframes.canvas.Canvas, f: Font, s: str, size: f64,
            col: bframes.color.Color, align: bframes.geom.Align,
            tracking: f64, t: bframes.geom.Transform)

// extras
pub fn parse_bytes(move data: Vec<u8>, path_hint: str) -> Font fails { std.sys.IoError }
pub fn coverage_at(d_em: f64, band_em: f64) -> f64
```

`load` reads the whole file, validates magic/version/sizes/record bounds/offset
ranges and returns `std.sys.IoError { kind: IoKind.Invalid, path }` for a corrupt
atlas (missing file propagates the filesystem `IoError`). It never traps on bad
input. `Font.name` comes from the file's name field, falling back to the path
base name. `parse_bytes` is the same parser without I/O.

Metrics (`size` is in local units — pixels before the transform `t`; all font
metrics are in em, so they are multiplied by `size`):

- `line_height(f, size) = max(0, (ascent + descent + line_gap) * size)`.
- `measure(f, s, size, tracking)`: splits `s` on `'\n'` and returns the width
  of the widest line in local units:
  `sum(advance_i * size) + tracking * (glyphs - 1)` (tracking is inserted
  between glyphs only, never trailing). Empty string → `0`.
- `draw(mut c, f, s, size, col, align, tracking, t)`: line 0's baseline is at
  local `y = 0`; line `k`'s baseline is `k * line_height`. Horizontal anchor:
  `Left` starts the pen at local `x = 0`, `Center` at `-width/2`, `Right` at
  `-width`. The pen advances by `advance * size + tracking`.
- Characters below U+0020 (other than `'\n'` which splits lines) are skipped
  without advancing. Unknown codepoints resolve to `f.fallback_cp` when present,
  else are skipped without advancing. Decoding handles 1–4 byte UTF-8.
- Non-positive or non-finite `size` means zero size: `measure`/`line_height`
  return `0`, `draw` does nothing. Non-finite `tracking` is treated as `0`.
  `draw` also does nothing for an empty string, a zero-sized canvas, `col.a <= 0`
  or a degenerate/NaN transform.

Rasterisation in `draw`: for each resolved glyph, its SDF grid rectangle is
mapped to local units (`x0 = pen + sdf_x0 * size`, `y_top = baseline - sdf_top *
size`, width `gw / ref_px * size`), then the glyph's local iteration rectangle
(ink bbox expanded by the AA band plus one canvas pixel) is transformed by `t`
and clamped to the canvas; the loop visits only those canvas pixels. For every
pixel centre `(px + 0.5, py + 0.5)` the inverse transform maps it to local
coordinates, then to em/grid coordinates as above, the four neighbours are
bilinearly sampled and the coverage is

```
band_em = (0.75 / scale_factor(t)) / size     // 0.75 canvas px AA band
coverage = smoothstep(d_em + band_em/2 over band_em)
```

and blended with `bframes.canvas.blend(mut c, px, py, col, coverage)` (which
applies `col.a * coverage` and clipping). Because the band is defined in canvas
pixels, glyph edges are anti-aliased equally at every scale and rotation.

## Limitations / notes

- TrueType `glyf` simple outlines only: no composite glyphs (skipped and
  reported), no CFF/OTF, no `cmap` format 12 (non-BMP codepoints fall back).
- No kerning, no OpenType shaping, no hinting; advances are `hmtx` values.
- No vertical writing; y-up in the atlas, y-down screen coordinates handled by
  the transform.
- `Glyph`/`Font` fields are public for tests and tooling; constructing a `Font`
  by hand is possible but callers should use `load`/`parse_bytes` (the renderer
  bounds-checks raw reads, so malformed data cannot trap).
- The `.bfont` files are the runtime artefacts; `assets/fonts/*.ttf` are only
  needed to re-bake.

## QA

- `work/ref_bake_font.py` — independent Python/SciPy+FreeType reference baker
  kept as a QA oracle (not shipped).
- `work/qa_oracle.py` — validates every baked `.bfont` (structure, advances vs
  fontTools, ink bboxes, SDF reconstruction vs FreeType reference).
- `work/qa_text.blood` + `work/qa_canvas.bak` — QA-only text sheet renderer
  (uses a temporary minimal canvas patch that is restored to the stub before
  handoff); output `work/text_qa.ppm` → `work/text_qa.png`, detail sheet
  `work/text_qa_detail.png`.
- `work/qa_bench.blood` — QA-only text draw benchmark.
- Blood tests live in `bframes/fontbake_ttf.blood`, `bframes/fontbake.blood`
  and `bframes/text.blood`.

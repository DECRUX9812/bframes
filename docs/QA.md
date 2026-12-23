# bframes — QA report

**Date:** 2026-12-22 (fresh pass 23:44–23:50 CST)
**Scope:** independent QA of `~/Code/bframes`. Repo treated read-only except this file. All builds/checks ran on a clean copy (`rsync -a --exclude .blood --exclude build --exclude work --exclude out --exclude target ~/Code/bframes/ /tmp/qa_doc_copy/`); scratch logs in `~/Code/bframes-scratch/qa_doc/`.
**Snapshot caveat:** results are for the 23:44 snapshot. The live tree was edited concurrently afterwards (`README.md` added; `examples/score/main.blood`, `examples/features/main.blood`, `assets/voice/*` touched) and was not re-tested.

## Environment

| Item | Value |
|---|---|
| Compiler | `~/.local/bin/bloodw` — blood 0.0.19 (`#5e13f0cd`, store vintage `#c0ae8ad1`) |
| OS / CPU | Linux 7.0.0-48-generic x86-64; Intel Xeon W-2135 @ 3.70 GHz, 10 logical CPUs; 95 GB RAM |
| External tools | ffmpeg 8.0.1-3ubuntu2 (libx264), ffprobe; python3 + numpy for the oracle |
| Repo | `~/Code/bframes` (not a git repo); 14,463 lines of `.blood` across `bframes/`, `examples/`, `tools/` |

## Verdict

| Area | Result | Evidence |
|---|---|---|
| Clean workspace check | **PASS** | `bloodw check` → `ok: check`, rc 0, 1.06 s wall |
| Unit/integration tests | **PASS** | `bloodw test` → picked 137, executed 137, passed 137, failed 0, skipped 0, refused 0, rc 0, 2.86 s |
| Build CLI + hello | **PASS** | `bframes.cli.main` 1.83 s; `hello.main` 4.62 s; `./build/hello still 0 /tmp/x.ppm` rc 0, 0.02 s, valid P6 1920×1080 |
| Encode smoke (30 f, 320×180, h264) | **PASS** | 0.10 s, 3,079 B mp4; ffprobe: h264, 320×180, 30/1, `nb_read_frames=30` |
| Lint | **PASS with findings** | 0 errors, 58 warnings, 15 advice (73 findings), 0.26 s; top: `unwired_export` 29, `needless_clone` 20, `large_copy_struct` 6 |
| Numeric/visual oracle | **PASS 19/19** | Fresh `oracle_rasters` + re-run `oracle_check.py` → 19 PASS, 0 FAIL |
| Hostile-input probe suite | **52/54 OK** | 2 known open low-severity failures (one assertion, one bounds trap); the 3 earlier failures are fixed and re-verified |
| CLI robustness matrix | **PASS (no crashes)** | 123 commands: 32 rc 0, 91 rc 1, 0 other exit statuses; 9 spot-reruns on live `build/bframes` agree |
| Non-Blood shipped-code audit | **PASS, with notes** | Shipped source is `.blood` only; external programs = ffmpeg (encode), bloodw (render build), own video binary; 2 stray ELF artifacts in tree |
| Known open bugs | **2 low** | `video.render_range` oversized spec; hand-built inconsistent `PpmImage` traps |

## Clean-build results (fresh copy, 23:44 snapshot)

| Step | Result | Time (wall) |
|---|---|---|
| `bloodw check` | `ok: check`, rc 0 | 1.06 s (2.07 u, 0.33 s, 253 MB) |
| `bloodw test` | `ok listed=0 picked=137 executed=137 passed=137 failed=0 skipped=0 refused=0`, rc 0 | 2.86 s (7.19 u, 1.23 s, 332 MB) |
| `bloodw build -o build/bframes bframes.cli.main` | `ok: built bframes.cli.main -> build/bframes`, rc 0 | 1.83 s (2.71 u, 0.64 s, 313 MB) |
| `bloodw build -o build/hello hello.main` | `ok: built hello.main -> build/hello`, rc 0 | 4.62 s (10.67 u, 1.23 s, 566 MB) |
| `./build/hello still 0 /tmp/x.ppm` | rc 0, `P6 1920 1080 255`, 6,220,817 bytes (= 17-byte header + 1920·1080·3) | 0.02 s |
| `bloodw lint` | rc 1 (findings exist): 0 errors / 58 warnings / 15 advice | 0.26 s |
| `./build/bframes encode smoke.raw smoke.mp4 --width 320 --height 180 --fps 30` | rc 0, "320x180 @ 30 fps, 30 frames, crf 18, preset medium", 3,079 B; ffprobe h264 320×180 30/1, 30 frames | 0.10 s (291.3 fps) |

`bloodw test` prints `listed=0` while picking/executing 137 — a harness counting quirk (same `listed=0` in the earlier pristine log with 129 tests), not a failure.

### Lint breakdown (fresh)

| Category | Count | Notes |
|---|---|---|
| `unwired_export` (warning) | 29 | public+tested API never reached from production (anim Track/Frame/ColorTrack, audio add_chord/add_sweep, color.from_f64, easing helpers, scene path builders, text.measure, ppm2png.crc32, …) |
| `needless_clone` (warning 15 + advice 5) | 20 | e.g. `bframes/cli.blood:668`, `canvas.blood` `write_ppm`, `fontbake.blood:499`, `tools/ppm2png.blood:150` |
| `large_copy_struct` (advice) | 6 | `canvas.LinearGrad` 96 B, `canvas.RadialGrad` 88 B, `canvas.Shader` 120 B, `fontbake.BakeReport` 72 B, `fontbake_ttf.TtfInfo` 152 B, `text.Glyph` 88 B (limit 64) |
| `unused_local` (warning) | 5 | `audio_tests.blood:363`, `video.blood:565`, `examples/launch/main.blood:306,655,675` |
| `silent_catch` (warning) | 4 | `cli.blood:100 parse_u64`, `video.blood:140 parse_u64_arg`, `ppm2png.blood:118 next_token`, `:129 parse_u64` |
| `empty_catch_swallow` (warning) | 4 | `text.blood:102,122`; `examples/score/main.blood:622,653` |
| `unused_needs` (advice) | 4 | `fontbake.main` (`Clock`, `Env`, `Fs`, `Stdio`) |
| `assertless_test` (warning) | 1 | test "bframes.text.text draw robust on degenerate input" asserts nothing |

### Earlier artifacts in `work/qa/logs/` (not re-run this pass)

- `pristine_check.log`: `ok: check` 0.70 s; `pristine_test.log`: 129/129 passed, 3.26 s (pre-fix, 129 tests; now 137).
- Full `hello` render, 300 frames @ 1920×1080 @ 30 fps: 1 worker 10.27 s total (render 6.06 s, 49.5 fps) vs 6 workers 6.11 s total (render 1.67 s, 179.7 fps); `pristine_render_hello.log`: render 1.75 s / 171 fps, total 8.58 s, out 274.5 KB.

## CLI robustness matrix

Source: `work/qa/cli_matrix.tsv` (123 rows from `cli_matrix.sh`). No timeouts and no non-signal crashes: every row exited 0 or 1.

| Group | rc 0 (`ok`) | rc 1 | Total |
|---|---|---|---|
| `bframes` top-level (help/version/dispatch) | 10 | 4 | 14 |
| `bframes encode` | 8 | 31 | 39 |
| `bframes ppm2png` | 5 | 20 | 25 |
| `bframes render` | 2 | 19 | 21 |
| `hello` example binary | 7 | 17 | 24 |
| **Total** | **32** | **91** | **123** |

Verified behaviour:
- Bad input → rc 1 with a `bframes …:` (or `hello:`) reason on **stderr**; stdout empty except `help`/`--help` usage, which go to stdout rc 0. `version`/`-V`/`--version` → `bframes 0.1.0` rc 0; no-args/`help`/`-h`/`--help`/`info`/`""` → banner rc 0. Commands are case-sensitive (`ENCODE` → unknown command, rc 1).
- `encode` validates: paths non-empty/exist, raw size a positive multiple of the frame size `w·h·3` (message "not a positive multiple of 768 (16x16 RGB24 frame size)"), width/height/fps > 0, u64 overflow literals rejected, crf 0..51, preset non-empty, unknown/missing flags and wrong positional count. `--crf 51`, 1×1 and 3×3 odd dims succeed; `--crf 999` rejected.
- `ppm2png`: only P6 maxval 255. Missing/empty/garbage/P3/truncated/0×0/negative-dims/absurd-dims files, bad scale (0, 17, -1, abc, missing) and wrong arg counts all rc 1 with specific messages; valid 2×2 → 82 B PNG, scale 2 → 120 B; 1920×1080 `hello_60.ppm` converts (6,222 B PNG).
- `render`: entry/args/flags/workers/crf/preset/audio-exists/`--skip-build` binary-exists validated; binary name is checked (`../evil`, `a/b`, `""` rejected: "is not a usable binary name"); output dir rejected; missing entry shows the compiler error (rc 1).
- `hello`: `info` prints `1920 1080 30 300`; `still <idx> <out.ppm>` works for 0, 60, 299 and rejects abc/-1/overflow/unwritable/missing args; `raw <out> <start> <count>` requires both start and count.

Traps / rough edges (none are crashes):
1. **ffmpeg stderr leaks through unfiltered** on `encode --preset bogus` (x264 error + libav noise, then `bframes encode: ffmpeg failed (exit 234)` + `bframes encode: failed`), `encode` with no output extension, output path that is a directory, and audio that is garbage/empty; same for `render` with a directory output. rc is still 1 and bframes' own failure line is last (verified live).
2. **Failed `--preset bogus` encode leaves a 0-byte output file** (`bogus2.mp4` observed in `/tmp/qa_doc_cli`); no cleanup of partial output.
3. **Some failures only say `…: failed` with no reason**: `encode ok.raw /dev/null/x.mp4` → `bframes encode: failed`; `ppm2png <directory>` and `ppm2png … /dev/null/x.png` → `bframes ppm2png: failed`.
4. `encode` accepts any ffmpeg-muxable extension (`.avi` rc 0) — loose but harmless.
5. `hello raw out.raw u64max u64max` succeeds with "rendering 0 frame(s)" (empty range accepted, rc 0) — benign.
6. Library-level `video.encode_mp4(_with)` accepts `crf=999` (probe prints `crf_999 -> ok`); only the CLI enforces 0..51.
7. `bframes render <entry>` echoes the exact build command it runs (`…/bloodw build -o build/<name> <entry>`) to stderr; a wrong entry surfaces the raw compiler diagnostic.

Spot-reruns on the live `~/Code/bframes/build/bframes` (528,016 B, 22:59) in `/tmp/qa_doc_cli`, 9 commands: `version` rc 0 `bframes 0.1.0`; `foobar` rc 1 `bframes: unknown command 'foobar'` + banner on stderr; `encode ok.raw ok.mp4 16×16@10` rc 0 (0.07 s, 1.5 KB); `--preset bogus` rc 1 (ffmpeg noise, `ffmpeg failed (exit 234)`, `failed`, leaves 0-byte mp4); `encode … /dev/null/x.mp4` rc 1 `bframes encode: failed`; `ppm2png <dir>` rc 1 `bframes ppm2png: failed`; `ppm2png good.ppm good.png --scale 2` rc 0 `4x4 (scale 2) -> … (120 bytes)`; `render hello.main --name ../evil` rc 1 clean name message + `bframes render: failed`; `encode … noext` rc 1 (ffmpeg noise + `ffmpeg failed (exit 234)` + `failed`). All agree with the matrix.

## Numeric oracle — 19/19 PASS

`qa_probe oracle_rasters` re-rendered 16 PPMs into `/tmp/qa_oracle` (23:46) and `work/qa/oracle_check.py` (independent Python/numpy) re-run on them: **19 PASS, 0 FAIL**.

Rasteriser accuracy (relative area error vs analytic): rect fractional area 210.125 exact with 6 AA grey levels; solid rect exact (600×255, 7400×0); circle 0.016 %; ellipse 0.052 %; triangle 0.000 %; round rect 0.003 %; stroke capsule 0.089 %; rotated circle polygon 0.118 %; clip exact (outside max 0.0, inside min 255.0). Gradients: linear exact on every pixel (max diff 0.0, max vertical variation 0.0, 1/129/254); radial centre 250, pixel(60,50)=188 exact. Alpha: 0.5 coverage → 128, 0.25 → 64, 0.5 alpha fill → 128; group opacity 0.5 → 128. Text: `measure(BLOOD, 100) = 234.1797` vs ink bbox width 227, ink x=[24,250], y=[63,150] on baseline 150, 204 grey levels, coverage 13,681 px plausible; rotated 90° text ink present with expected direction (bbox x=[20,105], y=[154,195]). Scene rotate+moved exact (60 px at 255, neighbours 0).

## Hostile-input probe suite — 54 cases, 52 OK

Probe source `~/Code/bframes-scratch/qa_probe_src/probe` is QA-only, never copied into the repo. Rebuilt against the fresh snapshot in `~/Code/bframes-scratch/qa_doc/probe_ws` (workspace member `probe`, dep `bframes` = snapshot copy): `bloodw build -o build/qa_probe qa_probe.main` → rc 0, 5.30 s. All 54 cases run: 25.0 s wall (sum of case times 23,899 ms).

| Group | Cases | Result |
|---|---|---|
| canvas | 13 | 13 OK (perf: 2000 fill_rect 512×512 in 9 ms, 500 gradient round_rects 53 ms) |
| text | 7 | 7 OK (truncated fonts 12 tested/0 accepted; header/record byte flips 521 accepted / 243 rejected; random buffers 0/3000; structured bfont fuzz 268 accepted / 1232 rejected) |
| render | 9 | 9 OK; deep nesting drawn + dropped at depth 100, 1000, 4096, 5000; 3000 circles 256×256 in 24 ms; hostile clip/path/degenerate nodes/fonts OK |
| easing | 2 | 2 OK |
| anim | 3 | 3 OK (20,000 reversed keys 383 ms; 200,000 sorted keys 7 ms, 1000 `value()` 382 ms) |
| audio | 8 | 8 OK (huge-rate mix guard 16.85 s; notes hostile → peak 0.0/rms 0.0; chord peak 1.1155; loud WAV sample u16=32112 vs 32111 expected; 46 s/48 kHz perf: mix 20 ms, 100 drums 202 ms, 6-voice chord 236 ms, noise 13 ms, peak 5 ms) |
| video | 6 | 5 OK + `video_render_hostile` rc 2 (**B1**) |
| tools | 3 | 2 OK + `tools_ppm_inconsistent_struct` rc 101 (**B2**); parse_ppm hostile 11 accepted / 22 rejected; random PPM 0/4000 |
| cli / geom / oracle | 3 | 3 OK (dispatch 60 cases rc0=13 rc1=47, 0 crashes) |

Slowest cases: `audio_mix_hostile` 16.85 s (deliberate 1e7-rate guard), `render_deep_5000` 2.03 s, `render_deep_4096` 1.37 s, `video_encode_hostile` 0.94 s, `audio_perf` 0.50 s.
`video_encode_hostile` all 13 sub-cases as expected: zero w/h/fps, missing/empty raw, bad size, missing audio, missing out dir → ioerror; tiny 1×1, odd dims, crf_999, valid → ok; bogus preset → ioerror.

Versus the pre-fix baseline (`work/qa/all_cases.txt`): 49/54 OK, 24 FAIL assertions in 4 cases plus 1 trap. On current sources 3 of those 4 cases now pass; the remaining 2 failures are the known open bugs below.

## Bug list

| # | Severity | Area | Summary | Repro | Status |
|---|---|---|---|---|---|
| B1 | Low | `bframes.video` | `render_range` on absurd spec returns Ok and writes 0 bytes instead of failing | `let s = bframes.video.spec(100000, 100000, 10, 2); bframes.video.render_range(path, s, [], draw_ok, 0, 2)` → Ok, file 0 bytes (expected 60,000,000,000 B); probe `video_render_hostile` prints `info render_range spec(100000x100000, 2 frames) -> ok, bytes=0 (expected 60000000000)` and `FAIL: oversized render_range returned ok with 0 bytes instead of an error`, rc 2 | **Known open** (reproduced fresh on snapshot). Related note: `still_ppm` on a 0×0 spec also returns ok (probe only logs it). Not reachable via CLI: `encode` validates raw size, resolution `u64max×2` is rejected ("too large") |
| B2 | Low | `tools/ppm2png` | Hand-built `PpmImage` with `pixels.len` inconsistent with `w·h` traps with a bounds check | `let img = bframes.tools.ppm2png.PpmImage { width: 4, height: 4, pixels: [1, 2, 3] }; bframes.tools.ppm2png.scale_nearest(img, 2)` → `blood trap: bounds_check in bframes:bframes.tools.ppm2png.scale_nearest at tools/ppm2png.blood:231: index 3 out of bounds for len 3`, rc 101 (probe `tools_ppm_inconsistent_struct`; `encode_png` on the same value was not reached) | **Known open** (reproduced fresh). Controlled trap, not memory corruption; unsupported misuse of a public field. CLI `ppm2png` parses files and never builds an inconsistent `PpmImage` (all 23 file/matrix rows rc 1/0 as expected) |
| B3 | — | `bframes.color` | `with_alpha(NaN)`/`mix(NaN)` returned NaN | Baseline `canvas_color_hostile`: 2 FAIL (`with_alpha(NaN).a is NaN`, `mix(t=NaN).r is NaN`) | **Fixed by main agent; verified** — fresh probe `OK canvas_color_hostile` (NaN clamped to 0; edge hex results unchanged) |
| B4 | — | `bframes.easing` | `cubic_bezier` with infinite/absurd control points produced NaN or ±1e291 | Baseline `easing_cubic_hostile`: 20 FAILs (NaN for inf inputs; `-2.97e284`, `2.0e291` for ±1e300) | **Fixed by main agent; verified** — fresh probe `OK easing_cubic_hostile` (finite, bounded ±1000) |
| B5 | — | `bframes.anim` | Hand-built track with a NaN-time key broke `value()` (10.0 instead of 15.0) | Baseline `anim_hostile`: `value(1.5) = 10.0 (expected 15 if NaN key ignored)`, 1 FAIL | **Fixed by main agent; verified** — fresh probe `OK anim_hostile`, `value(1.5) = 15.0` (NaN-time key ignored). Per main agent a finite key with NaN value still propagates NaN by contract (not independently probed) |

## "No non-Blood shipped" audit

- **Shipped executable source is Blood only.** `bframes/*.blood` (17 files: anim, audio, audio_tests, canvas, canvas_tests, cli, color, easing, fontbake, fontbake_ttf, geom, motion_tests, render, render_tests, scene, text, video), `examples/{hello,launch,score,features}/{main.blood,package.blood}`, `tools/ppm2png.blood`, plus `package.blood`/`workspace.blood` — 14,463 lines. `find bframes examples tools -type f ! -name '*.blood'` returns only `examples/hello/build/hello`.
- **No** C/C++/Rust/Python/JS/shell sources in the shipped dirs. `assets/` holds only data: `.ttf`/`.bfont` fonts, `blood.svg`, voice `.wav` files, `manifest.txt`. `docs/` is markdown.
- **External programs** (all via `std.sys.command` + `std.sys.Process`, argv vectors, no shell string):
  - `ffmpeg` — `bframes/video.blood:326` (`ffmpeg_argv`), `:420` (`encode_mp4_with`); encode only (libx264, optional audio mux). The only non-Blood program in the encode path.
  - `bloodw` — `bframes/cli.blood:432` (`render` build step; skipped with `--skip-build`).
  - the video's own built binary `build/<name>` — `bframes/cli.blood:454` (`info`) and `:483` (chunk worker invocation).
- **Stray artifacts in the tree** (not source, should not ship): root `./cli` — ELF 64-bit PIE, 95,208 B, 22:22; running `./cli` or `./cli version` prints nothing, rc 0 (stale build, not the current CLI), and `examples/hello/build/hello` ELF (plus `.blood` cache dirs at root and `examples/hello`, and `build/`, `out/`, `work/` dirs).
- This file, `docs/QA.md`, is the only file QA wrote in the repo; the probe harness lives outside at `~/Code/bframes-scratch/qa_probe_src/probe`.

## Gaps / not covered

- **Snapshot drift:** live tree changed after the 23:44 copy (`README.md`, `examples/score/main.blood`, `examples/features/main.blood`, `assets/voice/*`); fresh results apply to the snapshot only. No live `bloodw check/test` was run to avoid touching the live repo.
- **Full `bframes render` not re-run fresh** (only earlier artifacts for the 300-frame 1920×1080 `hello` render, 1 vs 6 workers, and a fresh `hello still`); render with `--audio` and parallel chunk reassembly rely on earlier logs/matrix.
- **Depth > 5000:** `render_deep_50000` is not in the 54-case list (its old log is 0 bytes); a manual run on the fresh probe produced no output within 20 s (killed, rc 124). So deep-tree behaviour is verified to depth 5000 only; unbounded depth is untested.
- **Audio is numeric only** (peaks, RMS, sample values, perf); no listening/perceptual check, and AAC muxing is covered only through ffmpeg exit codes.
- **Visual quality:** the oracle checks 16 synthetic rasters numerically; example outputs (`out/*.mp4`, `work/qa/stills/launch_*.jpg`) were not reviewed by a human in this pass.
- Single machine, Linux x86-64 only; no Windows/macOS, no GPU, single ffmpeg version (8.0.1).
- The probe suite is adversarial but finite and QA-written against the public API; passing it cannot prove absence of other bugs. Some findings are judgement calls (ffmpeg stderr passthrough, generic `failed` messages, leftover 0-byte output, library-level `crf=999` acceptance) and are reported as traps, not defects.
- `bloodw test` counting quirk (`listed=0` with 137 picked/executed).

## Artifacts

- Inputs (in repo): `work/qa/all_cases.txt`, `work/qa/case_logs/` (55 logs incl. empty `render_deep_50000.log`), `work/qa/cli_matrix.tsv` + `cli_matrix.sh`, `work/qa/logs/`, `work/qa/oracle_summary.txt`, `work/qa/oracle_check.py`, `work/qa/run_cases.sh`, `work/qa/stills/`.
- Fresh pass (scratch, outside repo): `~/Code/bframes-scratch/qa_doc/logs/fresh_test.log`, `fresh_lint.log`, `fresh_oracle_check.txt`; `~/Code/bframes-scratch/qa_doc/probe_ws/work/qa/fresh_cases.txt` + `case_logs/`; clean copy `/tmp/qa_doc_copy`; smoke files `/tmp/qa_doc_smoke/`; CLI spot-check fixtures `/tmp/qa_doc_cli/`.

## Summary

1. Clean copy builds and passes: `check` ok 1.06 s, 137/137 tests 2.86 s, `bframes` 1.83 s, `hello` 4.62 s + still PPM 0.02 s, lint 0 errors / 73 findings, 30-frame 320×180@30 encode 0.10 s confirmed by ffprobe as 30 h264 frames.
2. Numeric oracle 19/19 PASS on freshly rendered PPMs; hostile probe suite 52/54 OK on current sources (25.0 s).
3. CLI matrix: 123 commands, 32 rc 0 / 91 rc 1, zero timeouts or non-signal crashes; 9 live spot-reruns agree; traps are ffmpeg stderr passthrough, a leftover 0-byte mp4 on failed preset, and a few bare `…: failed` messages.
4. The main agent's three fixes are verified by fresh probes: color NaN clamp, `cubic_bezier` finite/bounded, anim NaN-time key ignored.
5. Two known low-severity bugs remain and reproduce: B1 oversized `video.render_range` returns ok with 0 bytes; B2 hand-built inconsistent `PpmImage` traps in `ppm2png.scale_nearest` (not reachable from the CLI).
6. Shipped code is Blood-only with external programs ffmpeg (encode), bloodw (render build) and the video binary; stray ELF artifacts `./cli` and `examples/hello/build/hello` linger; not covered: fresh full `render`, nesting beyond 5000, subjective quality, and edits landing after the 23:44 snapshot.

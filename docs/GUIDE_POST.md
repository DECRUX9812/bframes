# Guide film — post kit

**Film:** `out/guide.mp4` — "BLOOD in 54 seconds" (54.5 s, 1920×1080, 60 fps, stereo).
**Companion text:** [`docs/BEGINNER_GUIDE.md`](BEGINNER_GUIDE.md).
**Poster:** `out/guide_poster.png` · **Contact sheet:** `out/guide_contact.jpg`.

## One-line pitch

> A whole programming language in 54 seconds. No slides — the video is a Blood
> program that renders itself.

## Suggested post (X / LinkedIn / Mastodon)

```
Learn Blood in 54 seconds.

A systems language with no GC, no exceptions, and no hidden effects.
This entire video is one Blood program — rendered by this repo at 60 fps.

Film + beginner guide:
github.com/DECRUX9812/bframes

Language:
github.com/anomalyco/blood

Made with bframes, a programmatic video framework written 100% in Blood.
```

## Alt text

> 54-second motion-graphics tutorial on a dark background: a terminal types
> "bframes render guide.main out/guide.mp4", a giant BLOOD title slams in, then
> seven short lessons with code windows — a systems language (fast, safe, no
> GC), hello world returning an exit code 0, typed `let` values, errors as
> values with `?` and `catch`, `needs`/`fails` signatures, borrow/`mut`/`move`
> ownership, and a terminal showing `blood new app`, `blood test`,
> `blood run`. Ends with "THAT'S BLOOD." and `blood new app`.

## First reply (credit + how it was made)

```
Visuals, motion, and the 120 BPM score are pure Blood (bframes.*) — software
rasteriser, SDF type, synthesised drums/pads/arps. The narrator is a local
TTS stem mixed and ducked by Blood. ffmpeg only muxes the final H.264.
Full beginner guide + rebuild steps: github.com/DECRUX9812/bframes
```

## Shot list / what is on screen

| t (s) | Section | On screen |
|---|---|---|
| 0.0–4.5 | Intro | terminal line types itself → "BLOOD" + "A BEGINNER'S GUIDE · IN 54 SECONDS" |
| 4.5–11.5 | What is Blood | "A SYSTEMS LANGUAGE"; FAST / SAFE / NO GC; 4×4 memory-check panel scanning green |
| 11.5–21.5 | Hello, Blood | `pub fn main() -> u8 { 0 }` with ENTRY POINT / EXIT CODE callouts; giant 0 = SUCCESS; then `let` examples and str / u64 / bool cards |
| 21.5–29.5 | Errors as values | `std.sys.Fs.read_text("hello.txt")?` → giant `?`, IoError pill, PASS IT UP; then `try { load()? } catch { ... => "default" }` → CATCH |
| 29.5–36.5 | The signature | `fn run()`, `needs { std.sys.Fs }`, `fails { std.sys.IoError }` with side annotations |
| 36.5–43.5 | Ownership | BORROW. CHANGE. MOVE. — three cards, a Data chip moves borrow → mutate → own |
| 43.5–49.5 | Run it | terminal types `blood new app`, `cd app`, `blood test`, `blood run` with ok outputs |
| 49.5–54.5 | Your turn | "THAT'S BLOOD.", `blood new app` pill, repo links, "Make something that bleeds." |

## Facts used (no invented claims)

- Blood 0.0.19, pre-alpha; compiles to native code, checks ownership at compile
  time, no garbage collector, errors as values, explicit `needs` / `fails`
  signatures. Source: the installed Blood toolchain docs
  (`~/.local/blood/share/skill/SKILL.md`, `references/language.md`) and
  `github.com/anomalyco/blood`.
- `blood new app`, `cd app`, `blood test`, `blood run` verified on this machine
  against Blood 0.0.19 (fresh project in a scratch directory).
- The film is 1920×1080 at 60 fps, 3,270 frames, 54.5 s; the score and film
  binary are pure Blood, ffmpeg only muxes the MP4.

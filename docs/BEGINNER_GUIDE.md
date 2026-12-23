# Learn Blood in 54 seconds

**A beginner's guide to the Blood programming language** — the companion to the
short film [`out/guide.mp4`](../out/guide.mp4) (54.5 s, 1920×1080, 60 fps).

You do not need to know Rust, C, or Blood to follow this. If you can write a
for-loop in any language, you can read every line on this page. The film is the
fast tour; this page is the same tour with room to breathe and copy-paste
commands.

> **What is Blood?** A pre-alpha (current version 0.0.19) systems language that
> compiles to native code and checks memory ownership at compile time. No
> garbage collector, no exceptions, and every function says what it needs and
> how it can fail. The compiler, standard library, and packages are written in
> Blood. Crypto and TLS packages are unaudited: not for production yet.

---

## 1. Install (once)

Blood needs **Clang 16+** and a prebuilt archive for your platform (Linux
x86-64-v3, Linux arm64, or macOS 15+ arm64).

1. Open <https://github.com/anomalyco/blood/releases> and check for the latest
   archive (`v0.0.19` archives may still be pending publication while 0.0.19
   rolls out).
2. Run the installer described in the release:

   ```sh
   sh install.sh
   export PATH="$HOME/.blood/bin:$PATH"
   blood --version
   ```

On this workstation Blood is installed under `~/.local/blood` and invoked with
`~/.local/bin/bloodw` (a wrapper that exports the Clang 21 environment). If
that is your setup, use `bloodw` wherever this guide says `blood`.

---

## 2. Your first program (one command)

```sh
blood new app
cd app
blood check
blood test
blood run
```

`blood new app` creates a tiny package with one source file and one passing
test:

**`package.blood`**

```blood
Package {
    name: "app"
    version: "0.1.0"
    entry: "app.main"
}
```

**`main.blood`**

```blood
namespace app

pub fn greet() -> str {
    "hello from app\n"
}

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    std.sys.Stdio.write_out(greet())?
}

test "greets" {
    assert greet() == "hello from app\n"
}
```

`blood run` prints `hello from app`. That is a complete Blood program: no
imports, no build script, no dependency lock-in for a hello world.

### The three verbs you will use every day

| Command | What it does |
|---|---|
| `blood test` | runs the tests your change reaches (an inner loop) |
| `blood check` / `blood lint` | whole-program type/ownership check and lint findings |
| `blood build -o build/app app.main` | compiles the entry to a native binary |
| `blood run` | builds and runs the package entry |

A one-file program builds in milliseconds; skip `blood check` and `blood lint`
while iterating and run both before you ship.

---

## 3. Values have types

Every value has a concrete type, and every literal binding names it.

```blood
let answer: u64 = 42
let name: str = "Blood"
let pi: f64 = 3.14159
let ok: bool = true
```

- **`let` bindings are mutable by default.** There is no `let mut` — write
  `let count: u64 = 0`, then `count += 1`.
- **Annotate literals.** `let x: u64 = 42` is right; `let x = 42` is refused
  with `untyped_literal`, because a bare number has no type of its own.
- Common scalar types: `u8`, `u64`, `i64`, `f64`, `bool`, `str`, `u8`.
- `str` is a UTF-8 string value; it can hold short strings inline and owns
  heap strings. `s.len()` counts bytes; `.chars()` iterates characters.
- Composite types: `Vec<T>`, `Map<K, V>`, `Set<T>`, `Option<T>`, `Result<T, E>`,
  structs, enums, and tuples `(A, B)`.
- `Option` and `Result` are built in. Write `.Some(x)`, `.None`, `.Ok(x)`,
  `.Err(e)` and unwrap with `??`:

```blood
let first: Option<u64> = .Some(7)
let n: u64 = first ?? 0

let parsed: u64 = std.num.parse_u64("123") ?? 0
```

Strings interpolate with `$`:

```blood
let who: str = "world"
let msg: str = "hello $who (${1 + 1})"
```

---

## 4. Functions, `main`, and exit codes

```blood
fn add(a: u64, b: u64) -> u64 {
    a + b
}
```

- `fn` declares a function; `pub fn` exports it to other files.
- Parameters **borrow by default**: a borrowed parameter is read-only.
- `mut` makes a mutable borrow; `move` transfers ownership (see §6).
- Functions accept `needs` (effects they require) and `fails` (error types
  they can produce), plus a return type:

  ```blood
  fn read_log() -> str needs { std.sys.Fs } fails { std.sys.IoError } { ... }
  ```

- `main` is the entry point. Return `u8` for an exit status (`0` means
  success); a `main` that returns nothing exits zero when it does not fail:

```blood
pub fn main() -> u8 {
    provide { std.sys.Host } {
        try { run()? 0 } catch { std.sys.IoError { .. } => 1 }
    }
}
```

The `provide { std.sys.Host } { ... }` block installs the operating-system
"host" that programs need for files, clocks, and stdio. Programs that only need
stdio can simply say `needs { std.sys.Stdio }` in `main` (as the `blood new`
template does) and run directly.

Tests live in the same file next to the code:

```blood
test "add" {
    assert add(2, 2) == 4
}
```

`blood test` runs them and prints `passed=N failed=0`.

---

## 5. Errors are values

Blood has **no exceptions**. A function that can fail lists the error types in
its `fails` clause; callers either handle the error or pass it up.

```blood
fn load() -> str fails { std.sys.IoError } {
    std.sys.Fs.read_text("hello.txt")
}
```

- **`?` passes an error up.** After `f()?`, if `f` returned an error, the
  current function returns that error instead of continuing. That is why the
  enclosing function has to declare `fails { ... }`.
- **`try` / `catch` handles it.** `try` evaluates a block and catches what it
  fails with:

  ```blood
  let text: str = try { load()? } catch {
      std.sys.IoError { kind: _, path: _ } => "default text"
  }
  ```

  `catch { _ => fallback }` is a catch-all. In the code above `std.sys.IoError`
  is a struct pattern: `{ .. }` matches any remaining fields.
- **`Option` uses `??`**, not `?`. `value ?? fallback` works on `Option`.
- Three ways to handle a `Result`-like call in practice: `?` to propagate,
  `try { ... } catch { ... }` to handle, and `??` for a plain fallback value.

---

## 6. Ownership in three words: borrow, change, move

Blood checks ownership when you compile, so there is no garbage collector
running under your program. The rules fit in one function signature:

```blood
fn read(d: Data)             // borrow: look, don't keep
fn edit(mut d: Data)         // change: exclusive access
fn keep(move d: Data)        // move: ownership transfers to keep
```

- **Borrow (default):** a parameter without `mut` or `move` borrows the value
  read-only. The caller keeps ownership.
- **Change (`mut`):** `mut` is an exclusive borrow. Declare
  `fn bump(mut n: u64)` and call `bump(mut n)`. A method call on a `Vec` or
  `Map` (`list.push(x)`) applies `mut` to the receiver for you.
- **Move (`move`):** `move` takes ownership. After a move the original binding
  cannot be used again; use `.clone()` when you truly need two owners.
- For `for x in mut xs` the loop edits items in place; `for x in move xs`
  consumes the collection.
- Add `@derive(Copy)` to a small struct or enum when plain bitwise copying is
  what you want.

There is no `let mut` and no reference syntax `&`/`*` to memorize: write
`mut` on a parameter and at the call site, or `move` to hand a value over.

---

## 7. Control flow, collections, and small idioms

```blood
if n > 10 { ... } else { ... }

for i in 0..10 { ... }          // half-open range
for x in items { ... }          // borrows items
while ready { ... }

let items: Vec<u64> = []
items.push(1)

let scores = Map.new<str, u64>()
scores.insert("ada", 99)

match kind {
    .Some(v) => v,
    .None => 0,
}
```

- Empty literals: `[]` makes an empty typed `Vec`, `Map`, or `Set`
  (e.g. `let xs: Vec<u64> = []`).
- `if x is .Some(v) { ... }` tests and binds in one line.
- `??` gives an `Option` default; `.is_some()` / `.is_none()` test one.
- `std.sys.Fs.read_text(path)?`, `std.sys.Fs.write_text(path, text)?` and
  `std.sys.Fs.exists(path)?` are the everyday file calls (they need
  `std.sys.Fs`).
- Print with `std.sys.Stdio.write_out(s)?` (inside `provide { std.sys.Host }`)
  or `dbg(expr)` while debugging.

### Five traps that catch every new Blood programmer

1. **Unannotated literals** — `let x = 42` will not compile. Write
   `let x: u64 = 42`.
2. **`let mut` does not exist** — bindings are already mutable; `mut` only
   belongs on parameters and call sites.
3. **You cannot return an array literal** — array literals are borrowed views.
   Return a copy or build a `Vec` instead.
4. **Comments are `//` only** — `/* ... */` is refused.
5. **One statement per line, and a trailing value needs a return type** — a
   function that returns `u64` must end in an expression and declare `-> u64`.

---

## 8. Packages, workspaces, and the toolbox

- **Package:** a folder with `package.blood` and `.blood` files. The manifest
  names the package and its `entry` (for example `app.main`).
- **Dependency:** add a `Dep` with a path:

  ```blood
  Package {
      name: "myvideo"
      version: "0.1.0"
      entry: "myvideo.main"
      deps: [Dep { name: "bframes", source: .Path { path: "../.." } }]
  }
  ```

- **Workspace:** a `workspace.blood` lists member packages:
  `Workspace { members: [".", "examples/hello", ...] }`.
- **`.blood/`** is the compiler's store, created on your first build. Leave it
  alone; `blood check`, `blood test`, and `blood build` keep your sources
  byte-for-byte intact.

**Ask the toolchain instead of guessing.** These commands print the truth for
the version you have installed:

| Question | Command |
|---|---|
| What can the language do? | `blood guide` |
| What is the exact signature? | `blood show --sig std.sys.Fs.read_text` |
| What does this file export? | `blood map --sig std/fs.blood` |
| What packages already exist? | `blood guide packages` |
| How do I start a project? | `blood new app` |

A good habit: `blood guide std` then `blood show --sig <symbol>` before you
write a call you have not used yet.

---

## 9. Where to go next

- **The film:** [`out/guide.mp4`](../out/guide.mp4) — the same seven lessons
  with motion, sound, and a narrator. Rebuild it with:

  ```sh
  ~/.local/bin/bloodw build -o build/guide_score guide_score.main
  ./build/guide_score
  ~/.local/bin/bloodw build -o build/bframes bframes.cli.main
  ./build/bframes render guide.main out/guide.mp4 --workers 9 --audio out/guide_audio.wav
  ```

- **Blood itself:** <https://github.com/anomalyco/blood> — compiler, standard
  library, guides, and release downloads. There is a detailed language
  reference in the installed toolchain at
  `~/.local/blood/share/skill/references/language.md` (and the shipped manual
  at `~/.local/blood/share/skill/SKILL.md`).
- **This repo, bframes:** <https://github.com/DECRUX9812/bframes> — a
  programmatic video framework written in Blood, and the reason this guide is
  itself a Blood program. The `bframes` sources double as a worked example of
  structs, enums, effects, error values, and ownership in a real codebase.
- **The original idea:** [`dmtrKovalenko/fframes`](https://github.com/dmtrKovalenko/fframes),
  "video vibe coding"; `bframes` is its Blood rewrite.

> **Pre-alpha reality check.** Blood is at 0.0.19 and moving quickly: syntax
> can change between releases, and the standard crypto/TLS packages are
> explicitly unaudited. Pin a version in your notes, keep learning projects
> small, and run `blood check` + `blood test` after every pull.

**Make something that bleeds.**

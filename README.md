# JogSDL

Hand-written [SDL3](https://www.libsdl.org/) bindings for the [Jog](https://github.com/Jog-lang) language, plus a window smoke app. The software raycaster lives in [JogEngine](https://github.com/Jog-lang/JogEngine).

Linux x86-64 is the first supported target. Windows and macOS `link.*` lines are listed in `jog.mod` for later.

**Toolchain:** **jog-v2 only** (`JOG=~/.local/bin/jog-v2`). Seed C `jog` and develop/`jogc` are historical — not live targets for this repo. Prefer `jog-build` + `libdir` (rpath); avoid leaving `$JOG` pointed at seed.

Browser / `--target wasm32-emscripten` needs tip **v2** with JogCompiler [#39](https://github.com/Jog-lang/JogCompiler/pull/39) (Jog fn libc mangle) and [#40](https://github.com/Jog-lang/JogCompiler/pull/40) (extern call / prototype emit — fixes `RuntimeError: unreachable` in the MainLoop).

| | |
|---|---|
| Repo | https://github.com/Jog-lang/JogSDL |
| Local path | `/home/plague_doc/Documents/Projects/Jog/JogSDL` |
| SDL3 pin | **3.4.18** |
| Tarball sha256 | `9c75cf16330322c217dedd2e0609f1124f1b54b8633e763467b4684d0f4334a3` |

## Two-layer model

Public apps import **`jog_sdl.sdl`** and **`sdl.*`** packages. Raw `@link("SDL3")` / `SDL_*` live in unexported **`sdl3.*`**.

```
app  →  sdl / sdl.* (Jog names, errors, handles, enum+pack flags)  →  sdl3.* (extern)  →  libSDL3
```

| Package | Role |
|---|---|
| `sdl` | Facade: `Init(...InitFlag)` / `Quit`, `SDLError`, shared enums/constants. |
| `sdl.window` / `sdl.render` / `sdl.events` / `sdl.input` / `sdl.timer` / `sdl.surface` | Hand-written KEEP idiomatic API (textures: static+streaming, `update_rect`/lock, `draw_texture_rect`, typed `Surface` + LoadBMP/PNG + `create_texture_from_surface`). |
| `sdl.<category>` | Idiomatic wrappers over `sdl3.<category>`. Variadics / macro-only entry points omitted — see [`docs/friction-v1.md`](docs/friction-v1.md). |
| `sdl.gpu` | SDL_GPU KEEP (createinfo pack plane, swapchain `*u32`) — dust2 PresentBackend smoke. |
| `sdl3.<category>` | Internal raw externs (~1100 `SDL_*` symbols, pin 3.4.18). |

API docs live in **comments on Jog declarations** (plus links to the [SDL3 wiki](https://wiki.libsdl.org/SDL3)).

## Layout

```
JogSDL/
  jog.mod                 # module jog_sdl (library), export sdl + sdl.*, link + libdir
  sdl/sdl.jog             # Init/Quit facade + SDLError + flag enums
  sdl/<category>/         # idiomatic packages (window, render, audio, …)
  sdl3/<category>/        # raw @link("SDL3") per SDL header category
  examples/window/        # window_demo executable
  scripts/fetch-sdl3.sh
  scripts/build-sdl3.sh
  scripts/build-sdl3-emscripten.sh
  scripts/check-sdl3-sync.sh
  scripts/check-idiomatic-sdl.sh
  scripts/check-sdl-public-api.sh
  scripts/gen_sdl3_bindings.py
  scripts/gen_idiomatic_sdl.py
  prefix/                 # local SDL3 install (gitignored)
  prefix-emscripten/      # Emscripten static SDL3 (gitignored)
  vendor/SDL3-3.4.18/     # extracted source (gitignored)
```

### Wave status (SDL3 3.4.18)

| Wave | Categories | Status |
|---|---|---|
| 0 | Package split, sync script | done |
| A | init, error, hints, properties, log, assert, version, selective stdinc | done (raw) |
| B | video, render, pixels, blendmode, rect, surface, clipboard, vulkan, metal, camera | done (raw) |
| C | events, keyboard, keycode, scancode, mouse, joystick, gamepad, touch, pen, sensor, hidapi | done (raw) |
| D–K | haptic, audio, gpu, thread/mutex/atomic, timer/time, filesystem/storage/iostream/asyncio, platform/cpuinfo/endian/bits, loadso/process/power/messagebox/dialog/tray/locale/system/guid/misc/main, thin GL bridge | done (raw) |

After changing raw externs: `./scripts/check-sdl3-sync.sh`. Public signature gate: `./scripts/check-sdl-public-api.sh`.

## Build SDL3 into `prefix/`

Needs `cmake`, `ninja`, `curl`, and the usual X11/Wayland/audio development packages on Fedora.

```bash
cd /home/plague_doc/Documents/Projects/Jog/JogSDL
chmod +x scripts/*.sh
./scripts/fetch-sdl3.sh
./scripts/build-sdl3.sh
```

That installs shared `libSDL3.so` under `prefix/lib` (or `prefix/lib64`) and headers under `prefix/include/SDL3/`. On Fedora, if CMake installs only `lib64`, the script also creates `prefix/lib` → `lib64` so `libdir.linux ./prefix/lib` does not warn.

## Day to day

- Open this folder in Cursor (JogLSP already installed on this machine).
- Compiler / build tool: `JOG=~/.local/bin/jog-v2`, `JOG_BUILD=~/.local/bin/jog-build`.
- Rebuild SDL only when upgrading the pin (`SDL3_VERSION` / sha256 in `scripts/fetch-sdl3.sh`).
- Extend `sdl3/<category>/` for new raw APIs; wrap them in `sdl/<category>/` before apps use them.

### Check / gates

```bash
export JOG=~/.local/bin/jog-v2
cd /home/plague_doc/Documents/Projects/Jog/JogSDL
./scripts/check-sdl3-sync.sh
./scripts/check-idiomatic-sdl.sh
./scripts/check-sdl-public-api.sh
```

### Build and run the smoke app

`jog.mod` lists `libdir.linux ./prefix/lib64` (and `./prefix/lib`). After `scripts/build-sdl3.sh`, `jog-build` merges those paths and passes `--libdir` to `jog` (rpath on native).

```bash
export JOG=~/.local/bin/jog-v2
export JOG_BUILD=~/.local/bin/jog-build
ROOT=/home/plague_doc/Documents/Projects/Jog/JogSDL

cd "$ROOT/examples/window"
"$JOG" build . -o out/window_demo
./out/window_demo
# or: "$JOG_BUILD" build -o out/window_demo && "$JOG_BUILD" run
```

Close the window or press Escape to exit.

Raycaster demos moved to **[JogEngine](https://github.com/Jog-lang/JogEngine)** (`examples/raycaster`, pack sibling JogSDL as `.jogz`).

## Browser (Emscripten)

Requires [emsdk](https://emscripten.org/) (`emcc` / `emcmake` on `PATH`) and jog-v2 with `--target wasm32-emscripten`.

One-shot starters (build if needed, then serve or run):

```bash
source ~/emsdk/emsdk_env.sh   # if emcc not already on PATH
export JOG=~/.local/bin/jog-v2
export JOG_BUILD=~/.local/bin/jog-build

# Once from repo root (SDL browser demos only):
./scripts/fetch-sdl3.sh
./scripts/build-sdl3-emscripten.sh   # → prefix-emscripten/lib/libSDL3.a

./examples/window-emscripten/start.sh          # http://127.0.0.1:8000/window.html
```

Flags: `--rebuild`, `--serve-only` / `--build-only`, `--port N` (browser demos). Helpers live in `scripts/emscripten-example-env.sh`.

Manual build (same as the starter):

```bash
cd examples/window-emscripten
"$JOG_BUILD" build --target wasm32-emscripten -o out/window.html
python3 -m http.server -d out 8000
```

`jog.mod` carries `link.emscripten SDL3` and `libdir.emscripten ./prefix-emscripten/lib`.

### Browser audio click-gate

`sdl.audio` KEEP helpers (`OpenDefaultPlaybackStream`, `PutAudioStreamData`, …) work under Emscripten, but **browsers may keep playback silent until a user gesture** (click / tap / key on the page). Opening the device can succeed while PCM is discarded; SDL3 resumes the Web Audio context after user activation. This is autoplay policy, not a binding bug.

App authors should gate first sound explicitly — e.g. a “Click to play” HTML shell before `main`, or unmute / `ResumeAudioStreamDevice` / start pushing PCM on the first in-app click or key. Full guidance: JogDocs `projects/JogSDL.md` (Emscripten → Browser audio click-gate) and [SDL3 README-emscripten — Audio](https://wiki.libsdl.org/SDL3/README-emscripten). Do not `go` from audio callbacks; push from the tick/main thread when using the KEEP stream helpers.

## Out of scope

`SDL_test_*`, `SDL_oldnames`, glext dump, full stdinc dump, headers absent from 3.4.18, bindgen as a build step, Windows CI, publishing to a registry.

## CI

`.github/workflows/ci.yml` (GitHub Actions) runs the three binding gates on linux — `check-sdl3-sync.sh`, `check-idiomatic-sdl.sh`, `check-sdl-public-api.sh` (needs ripgrep only; no SDL3 build or display).

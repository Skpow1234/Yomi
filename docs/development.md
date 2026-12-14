# Yomi - Local development

How to build, test and run Yomi locally (layout: [architecture.md](architecture.md)).

**There is no `CMakeLists.txt` yet.** This repo is a documentation baseline; the commands below
describe the intended workflow and start working with the first code. Until then there is
nothing to build.

Yomi is an executable. The UI needs a terminal, so use `podman run -it` to try it by hand.
`--help`, `--version`, usage errors and `--plain` work without one.

CMake options (planned): `-DYOMI_WARNINGS_AS_ERRORS=ON` (CI uses it on Linux) and
`-DYOMI_BUILD_TESTS=OFF` (tests default to ON only when Yomi is the top-level project).

## Quick start (this repo only)

Clone only this repo. Dependencies are fetched automatically (see [Dependencies](#dependencies)).

```powershell
git clone https://github.com/Skpow1234/Yomi.git
cd Yomi
```

Native Windows (gcc / MinGW-w64):

```powershell
cmake -S . -B build-win -G "MinGW Makefiles"
cmake --build build-win
ctest --test-dir build-win -L unit --output-on-failure
```

Native Windows (MSVC, from "Developer PowerShell for VS"):

```powershell
cmake -S . -B build-msvc
cmake --build build-msvc --config Debug
ctest --test-dir build-msvc -C Debug -L unit --output-on-failure
```

Podman (Linux, gcc):

```powershell
podman build -t yomi-dev -f Containerfile .
podman run --rm -it -v "${PWD}:/work/Yomi" -w /work/Yomi yomi-dev bash
# inside the container
cmake -S . -B build-linux -G Ninja
cmake --build build-linux
ctest --test-dir build-linux -L unit --output-on-failure
```

Use a separate build folder per environment (`build-win`, `build-linux`, `build-msvc`) so CMake
caches do not clash.

The exact check that is run before every push (a throw-away build directory inside the
container, so no root-owned files land in the repo; fetches the upstream repos by tag):

```powershell
podman build -t yomi-dev -f Containerfile .
podman run --rm -v "${PWD}:/work/Yomi" -w /work/Yomi yomi-dev bash -c "cmake -S . -B /tmp/b -G Ninja -DYOMI_WARNINGS_AS_ERRORS=ON && cmake --build /tmp/b && ctest --test-dir /tmp/b --output-on-failure"
```

Release and ASan + UBSan variants, and flakiness checks for the pty tests:

```powershell
podman run --rm -v "${PWD}:/work/Yomi" -w /work/Yomi yomi-dev bash -c "cmake -S . -B /tmp/r -G Ninja -DCMAKE_BUILD_TYPE=Release -DYOMI_WARNINGS_AS_ERRORS=ON && cmake --build /tmp/r && ctest --test-dir /tmp/r --output-on-failure"
podman run --rm -v "${PWD}:/work/Yomi" -w /work/Yomi yomi-dev bash -c "cmake -S . -B /tmp/a -G Ninja -DCMAKE_BUILD_TYPE=Debug -DYOMI_WARNINGS_AS_ERRORS=ON -DCMAKE_C_FLAGS='-fsanitize=address,undefined -fno-sanitize-recover=all -fno-omit-frame-pointer' -DCMAKE_EXE_LINKER_FLAGS='-fsanitize=address,undefined' && cmake --build /tmp/a && ctest --test-dir /tmp/a --output-on-failure && ctest --test-dir /tmp/a -L integration --repeat until-fail:30"
```

Try it by hand in a pseudo-terminal (`-it`):

```powershell
podman run --rm -it -v "${PWD}:/work/Yomi" -w /work/Yomi yomi-dev bash -c "cmake -S . -B /tmp/b -G Ninja >/dev/null && cmake --build /tmp/b >/dev/null && /tmp/b/yomi README.md"
```

Plain mode needs no `-t`: `/tmp/b/yomi README.md --plain | head`.

---

## Dependencies

Authoritative list: [relations.md#requires](relations.md#requires). Yomi needs Chakai,
Ishidatami, Shiori and Irodori (hard); Kuchi arrives through Chakai only. There are no optional
dependencies.

Dependencies are resolved by git tag with CMake `FetchContent`, declared in
`cmake/Dependencies.cmake` (planned):

```cmake
# cmake/Dependencies.cmake (abridged; one block per dependency)
include(FetchContent)

set(IRODORI_TAG "v0.3.0" CACHE STRING "Irodori git tag to fetch (use a vX.Y.Z tag once released)")
FetchContent_Declare(irodori
  GIT_REPOSITORY https://github.com/Skpow1234/Irodori.git
  GIT_TAG        ${IRODORI_TAG})
FetchContent_MakeAvailable(irodori)   # provides Irodori::irodori

set(KUCHI_TAG "v0.3.0" CACHE STRING "Kuchi git tag to fetch (use a vX.Y.Z tag once released)")
# ... Kuchi::kuchi, reached through Chakai only (Chakai's controlling-terminal mode needs >= v0.2.0)

set(SHIORI_TAG "main" CACHE STRING "Shiori git tag to fetch (use a vX.Y.Z tag once released)")
# ... Shiori::shiori; "main" is TEMPORARY: switch to v0.2.0 as soon as it exists

set(ISHIDATAMI_TAG "v0.3.0" CACHE STRING "Ishidatami git tag to fetch (use a vX.Y.Z tag once released)")
# ... Ishidatami::ishidatami

set(CHAKAI_TAG "v0.3.0" CACHE STRING "Chakai git tag to fetch (use a vX.Y.Z tag once released)")
# ... Chakai::chakai; M0 needs >= v0.3.0; M1 needs >= v0.3.1 (not yet released) for pager mode and --ui
```

- One CACHE variable per dependency: `IRODORI_TAG`, `KUCHI_TAG`, `SHIORI_TAG`,
  `ISHIDATAMI_TAG`, `CHAKAI_TAG`.
- **Bootstrap rule:** until the first tag of a dependency exists, its default pin is `main`.
  Shiori v0.2.0 does not exist yet, so `SHIORI_TAG` is `main` for now. Switch to the tag as soon
  as it exists; no Yomi release is tagged while a pin is `main`.
- **Chakai for M1:** Chakai v0.3.1 (the controlling-terminal option) is not released, and the tag exists only
  after Chakai ships it. Until then the M1 dev pin is `CHAKAI_TAG=main`, so Yomi M1 cannot be tagged; M0 keeps
  `CHAKAI_TAG=v0.3.0`. Once v0.3.1 exists, set the default to `v0.3.1`.
- **Order:** FetchContent keeps the first declaration of a name. Chakai and Ishidatami pin
  older Kuchi / Irodori tags in their own files, so Yomi declares Irodori, Kuchi and Shiori
  **before** Chakai and Ishidatami. Whether the transitive repos work with Yomi's newer pins is
  checked per release.
- **Headers vs behavior:** `yomi_core` takes only the *include directories* of the fetched
  Chakai and Shiori; the `yomi` executable links the real libraries, the unit tests link
  `tests/fakes/chakai_fake.c` and `tests/fakes/shiori_fake.c` instead.
- No optional dependencies, so there are no `YOMI_WITH_<DEP>` options.

---

## Working on several repos at once

The Foundation folder (`C:\Users\Juan\Desktop\Foundation\`) is only a local convenience. Nothing
in this repo requires it or any sibling checkout.

To work on Yomi and its upstreams together, override the fetched dependency with a local
checkout using CMake's built-in `FETCHCONTENT_SOURCE_DIR_<DEP>`:

```powershell
# native, repos side by side
cmake -S . -B build-win -G "MinGW Makefiles" `
  -DFETCHCONTENT_SOURCE_DIR_CHAKAI=../Chakai `
  -DFETCHCONTENT_SOURCE_DIR_ISHIDATAMI=../Ishidatami `
  -DFETCHCONTENT_SOURCE_DIR_SHIORI=../Shiori `
  -DFETCHCONTENT_SOURCE_DIR_IRODORI=../Irodori `
  -DFETCHCONTENT_SOURCE_DIR_KUCHI=../Kuchi
```

Inside Podman, mount the Foundation folder and point at `/work/<Name>`:

```powershell
podman run --rm -it -v "$((Resolve-Path ..).Path):/work" -w /work/Yomi yomi-dev bash
# inside the container
cmake -S . -B build-linux -G Ninja -DFETCHCONTENT_SOURCE_DIR_CHAKAI=/work/Chakai -DFETCHCONTENT_SOURCE_DIR_ISHIDATAMI=/work/Ishidatami -DFETCHCONTENT_SOURCE_DIR_SHIORI=/work/Shiori -DFETCHCONTENT_SOURCE_DIR_IRODORI=/work/Irodori -DFETCHCONTENT_SOURCE_DIR_KUCHI=/work/Kuchi
```

**Offline:** add `-DFETCHCONTENT_FULLY_DISCONNECTED=ON` together with the overrides. A local
checkout may be ahead of its tag; the default (no override) is what CI and other people get.

Keep personal overrides in `CMakeUserPresets.json` (gitignored):

```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "local-dev",
      "generator": "MinGW Makefiles",
      "binaryDir": "${sourceDir}/build-win",
      "cacheVariables": {
        "FETCHCONTENT_SOURCE_DIR_CHAKAI": "../Chakai",
        "FETCHCONTENT_SOURCE_DIR_ISHIDATAMI": "../Ishidatami",
        "FETCHCONTENT_SOURCE_DIR_SHIORI": "../Shiori",
        "FETCHCONTENT_SOURCE_DIR_IRODORI": "../Irodori",
        "FETCHCONTENT_SOURCE_DIR_KUCHI": "../Kuchi",
        "FETCHCONTENT_FULLY_DISCONNECTED": "ON"
      }
    }
  ]
}
```

**Release flow:** tag the upstream (e.g. Shiori `v0.2.0`) -> bump `SHIORI_TAG` here (replacing
`main`) -> run the integration tests (`ctest -L integration`, drives the binary through a pty;
Linux only) -> update `CHANGELOG.md` and the Requires table.

---

## Standalone mode

Cloning this one repo is enough to configure, build and run `ctest -L unit`. Upstream headers
(and the real code for non-faked parts) are fetched at the pinned tag. Fakes replace upstream
**behavior** (the runtime loop, Markdown rendering), never upstream headers.

| CTest label | What it covers | Needs |
|-------------|----------------|-------|
| `unit` | Argument parsing and exit codes, bounded input loading (temporary files), the viewer model (scroll, page, jump, resize re-wrap), plain output goldens, sanitizing at the boundary, link resolution and history (M1), outline and search (M2), limits and config parsing (M3); driven by `chakai_fake` with `shiori_fake` as the renderer | No terminal, no network |
| `integration` | The real `yomi` binary (real Chakai, Shiori, Ishidatami, Irodori, Kuchi) inside a pseudo-terminal it creates: keys, resize, quit paths, signals, termios restored, nothing on stdout in UI mode, `--plain` and not-a-tty fallback bytes and exit codes (the fallback exits 0), and (M1) pager mode: `cmd \| yomi` with the pty as controlling terminal and stdin from a pipe, and `--ui` (exit 3, empty stdout, exact stderr when there is no terminal) (`tests/test_*_pty.c`, Linux only) | A pty (works in a plain Podman container); no Windows console test |

Fakes:

| Fake | Replaces upstream behavior | What it provides | Path |
|------|---------------------------|------------------|------|
| `chakai_fake` | Chakai's run-time loop and its frame buffer | A scripted driver: start (init command + first frame), feed key / resize / tick messages -> `update` -> `view`, the captured last frame at a configurable size and colour level; no frame after a quit command. From M1 it also provides the **options entry point** (`chakai_run_ex`, experimental): it records the `ChakaiOptions` it was given (the terminal mode and the start-up command) and can return a scripted terminal error, so `--ui` / pager mode and the exit 3 path are unit-tested without a terminal. Message and command types are real | `tests/fakes/chakai_fake.{h,c}` |
| `shiori_fake` | Shiori's Markdown rendering | A tiny renderer implementing **only the subset of functions declared in the fetched `shiori/shiori.h` that Yomi calls** (render to styled lines at a width, links, headings): paragraphs wrapped at the width, lines starting with `#` as headings, `[text](target)` as links, everything else literal. Types and signatures come from the upstream header, which is why the exact function names are not listed here (Shiori is unreleased; see [contract.md](contract.md#open-items)) | `tests/fakes/shiori_fake.{h,c}` |
There is no `kuchi_fake`: Yomi never calls Kuchi (Chakai opens the terminal, see [contract.md](contract.md#decisions)).
Ishidatami (viewport, list, input) and Irodori (styling, width, truncation) are pure and are used
for real in unit tests; no fake is planned. Real Shiori is exercised only by `integration` tests,
so a Markdown rendering change in Shiori cannot make the unit tier flaky.
Tests never hard-code the Yomi version: they compare against `project(VERSION)`.

### pty integration tests

The pty harness (`tests/pty_harness.h`, planned) creates a pseudo-terminal, runs `yomi` as a
child with the pty as its controlling terminal, waits for specific output before sending each
key (no sleeps), and checks the exit code, the exact stderr text, that the terminal modes are
restored and that nothing of the UI reaches stdout. Scenarios include a `setsid` child with no
controlling terminal (plain fallback, exit 0; from M1 also `--ui`, exit 3 with nothing on stdout) and, from M1, stdin from a pipe. They cannot run
natively on Windows; there is no automated Windows console test.

What can NOT run in a container: Windows Terminal behavior, a real terminal emulator and the
Windows console backend (the pty tests only prove the POSIX side).

---

## Podman

Run from the root of this repo in PowerShell. Mount the parent folder so local override
checkouts are visible at `/work/<Name>` (only needed for the overrides above; a plain build
fetches everything by tag).

```powershell
# one-time: build the image
podman build -t yomi-dev -f Containerfile .

# start a shell in the container (repo + siblings mounted)
podman run --rm -it -v "$((Resolve-Path ..).Path):/work" -w /work/Yomi yomi-dev bash

# inside the container (fetches the upstream repos by tag)
cmake -S . -B build-linux -G Ninja
cmake --build build-linux
ctest --test-dir build-linux -L unit --output-on-failure
```

Trying `yomi` by hand needs `-it`; the tests do not (they create their own pty). Without `-t` the
container has no controlling terminal and `yomi FILE` falls back to plain output (exit 0; `yomi --ui FILE` exits 3 from M1).

If the mount is empty, run `podman machine start` first and make sure the repo is under a folder
shared with the Podman machine (`C:\Users\...` by default).

---

## Native Windows (gcc / MSVC)

Install a gcc toolchain (WinLibs build of MinGW-w64):

- Download: <https://winlibs.com/> (pick a UCRT, POSIX threads build)
- Or with winget: `winget install BrechtSanders.WinLibs.POSIX.UCRT`
- Alternative: MSYS2, <https://www.msys2.org/>

Open a new terminal so `gcc` is on `PATH`, then:

```powershell
gcc --version
cmake -S . -B build-win -G "MinGW Makefiles"
cmake --build build-win
ctest --test-dir build-win -L unit --output-on-failure
```

MSVC is also an option (see [tech-stack.md](tech-stack.md)); use the "Developer PowerShell for
VS" and `cmake -S . -B build-msvc`. Whether the UI supports native Windows at all is an open
item in [contract.md](contract.md#open-items).

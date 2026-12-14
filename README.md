# Yomi

**読み** — *reading*  
A terminal Markdown reader and pager. One C17 executable (`yomi`) on the Chakai Stack.

Requires: Chakai >= v0.3.0 (M0), Chakai >= v0.3.1 for M1 / pager mode (not yet released: the tag exists only after Chakai ships its controlling-terminal option; until then M1 cannot be tagged and its dev pin is `main`), Ishidatami >= v0.3.0, Shiori >= v0.2.0 (TBD, not released yet), Irodori >= v0.3.0; Kuchi transitive via Chakai only. See [docs/relations.md](docs/relations.md#requires).

## Status

**Documentation baseline only.** There is no code and no `CMakeLists.txt` yet; nothing can be
built. Everything below describes the planned behavior (see [docs/milestones.md](docs/milestones.md)
and [docs/contract.md](docs/contract.md)); all of it is `experimental`.

```text
yomi [FILE | DIR | -] [--theme light|dark|auto] [--width N] [--plain | --ui]
yomi --help | --version
```

```bash
yomi README.md                    # open a file, scroll, q to quit
yomi docs/                        # browse the Markdown files of a directory   (M2)
some-command | yomi               # pager mode: stdin is the document          (M1)
yomi README.md --plain > out.txt  # rendered text on stdout, no escape codes
yomi README.md --ui               # force the UI; exit 3 if no terminal   (M1)
                                  # (--ui together with --plain: usage error, exit 2)
```

The terminal UI is a scrollable view of the document rendered by Shiori (Markdown to styled
lines) inside an Ishidatami viewport, running on the Chakai runtime. When there is no usable
terminal, or with `--plain`, the rendered text is written to stdout instead (exit 0). Exit codes:
`0` ok (also after the plain fallback), `2` usage error, `3` no terminal (only with `--ui`: nothing
is written to stdout), `4` I/O error. Details:
[docs/contract.md](docs/contract.md#cli).

## Planned features by milestone

| Milestone | Release tag | Features |
|-----------|-------------|----------|
| M0 | v0.1.0 | Open one file, render, scroll (arrows, PgUp/PgDn, Home/End, letter keys (`j`/`k`)), quit, re-wrap on resize, `--help` / `--version`, plain fallback when not a terminal |
| M1 | v0.2.0 | Stdin / pager mode through the controlling terminal (needs Chakai >= v0.3.1), `--ui`, themes (light / dark / auto), `--width`, line numbers (off by default), links list, follow relative `.md` links with back / forward history |
| M2 | v0.3.0 | Outline (table of contents) pane or overlay with jump to heading, incremental search (`/`, `n`, `N`) with highlight, directory browser, mouse wheel when the runtime supports mouse |
| M3 | v0.4.0 | Hardening (huge files, soak, fuzzing of untrusted Markdown, terminal-restore guarantees), config file, man page |

Ideas beyond M3 (live reload, bookmarks, fuzzy finder, tabs, export, clipboard, syntax
highlighting, ...) are in [docs/roadmap.md](docs/roadmap.md).

Build and test (Linux, Podman; upstream repos are fetched by tag) once the first code exists:

```powershell
podman build -t yomi-dev -f Containerfile .
podman run --rm -v "${PWD}:/work/Yomi" -w /work/Yomi yomi-dev bash -c "cmake -S . -B /tmp/b -G Ninja -DYOMI_WARNINGS_AS_ERRORS=ON && cmake --build /tmp/b && ctest --test-dir /tmp/b --output-on-failure"
```

## Documentation

All project documentation lives in [`docs/`](docs/).

| Doc | What it covers |
|-----|----------------|
| [docs/overview.md](docs/overview.md) | What the project is, in/out of scope, summary |
| [docs/architecture.md](docs/architecture.md) | Planned layout, data flow, best approaches, tradeoffs |
| [docs/contract.md](docs/contract.md) | CLI grammar, keymap, exit codes, stdout/stderr rules, versioning, API stability |
| [docs/relations.md](docs/relations.md) | Requires table, place in the stack and relation to other packages |
| [docs/tech-stack.md](docs/tech-stack.md) | Language (C17), build, platform and library choices |
| [docs/milestones.md](docs/milestones.md) | Milestones M0-M3 and success metrics |
| [docs/roadmap.md](docs/roadmap.md) | Backlog beyond M3 (not scheduled, not a promise) |
| [docs/security.md](docs/security.md) | Security considerations for untrusted Markdown and links |
| [docs/development.md](docs/development.md) | Build, test and run locally (Podman and native gcc), dependencies, standalone mode, pty tests |

## Root files

- `CHANGELOG.md` - release notes
- `CONTRIBUTING.md` - rules: compile and test before pushing; at least 5 unit tests per feature; no `.cursor` folder (read it before contributing)
- `Containerfile` - Linux gcc build/test image (Podman or Docker)
- `.gitignore`
- Planned with the first code: `CMakeLists.txt`, `cmake/Dependencies.cmake` (pinned upstream tags), `include/`, `src/`, `tests/` (`unit` and `integration`)

## How to reference these docs

- **Inside this repo:** use relative links, e.g. `[architecture](docs/architecture.md)` from the root, or `[relations](relations.md)` between docs.
- **To a section:** append the heading anchor, e.g. `docs/milestones.md#milestones`.
- **From another project:** use plain text `Yomi/docs/<doc>.md` or the GitHub URL `https://github.com/Skpow1234/Yomi/blob/main/docs/<doc>.md`. Repos are independent; the sibling-folder layout (`Foundation/`) is only a local convenience.
- **In chat or commits:** use the short form `Yomi/docs/<doc>.md` (for example `Yomi/docs/contract.md`).

## Tech stack at a glance

C17. See [docs/tech-stack.md](docs/tech-stack.md) for details.

Build and run: [docs/development.md](docs/development.md) (Podman `Containerfile` included).

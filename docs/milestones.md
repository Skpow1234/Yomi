# Yomi - Milestones

## Milestones

| Milestone | Release tag | Requires (upstream) |
|-----------|-------------|---------------------|
| M0 - Open, render, scroll | v0.1.0 | Chakai >= v0.3.0, Ishidatami >= v0.3.0, Shiori >= v0.2.0 (TBD), Irodori >= v0.3.0 |
| M1 - Pager, themes, links | v0.2.0 | M0 set, but Chakai >= v0.3.1 (not yet released) for pager mode and `--ui` (controlling terminal; see [contract.md](contract.md#decisions)) |
| M2 - Outline, search, browser | v0.3.0 | M0 set; mouse wheel only if the runtime has mouse (TBD) |
| M3 - Hardening, config, man page | v0.4.0 | M0 set |

All upstream minimums are in [relations.md#requires](relations.md#requires). Nothing is
implemented yet: every checkbox below is open.

### M0 - Open, render, scroll (release: v0.1.0)
**Goal:** `yomi FILE.md` shows a rendered document that scrolls, re-wraps on resize and always restores the terminal.

**Deliverables:**
- [ ] Open one file - argument parsing, bounded read, errors with exit 4
- [ ] Render with Shiori into styled lines at the terminal width
- [ ] Scroll in an Ishidatami viewport - arrows, PgUp/PgDn, Home/End, letter keys (`j`/`k`), half pages
- [ ] Quit (`q`, Esc, Ctrl+C) with the terminal restored on every path
- [ ] Resize re-wraps and keeps the top line
- [ ] `--help` and `--version`
- [ ] Plain / no-colour fallback when not a terminal: rendered text on stdout, exit 0 (same as `--plain`); `--ui` is rejected with exit 2 (`not supported yet`) until M1

**Verify:** `ctest -L unit` (argument parsing, exit codes including `--ui` -> exit 2, viewer model driven by the Chakai fake and the Shiori fake, plain output goldens); `ctest -L integration` (the real binary in a pty: keys, resize, quit, termios restored, not-a-tty fallback); manual `yomi README.md` on a real terminal.

**Requires:** Chakai >= v0.3.0, Ishidatami >= v0.3.0, Shiori >= v0.2.0 (TBD), Irodori >= v0.3.0.

### M1 - Pager, themes, links (release: v0.2.0)
**Goal:** `cmd | yomi` works, the look is configurable and local Markdown links can be followed.

**Deliverables:**
- [ ] Stdin / pager mode through the controlling terminal (Chakai's controlling-terminal option, see [contract.md](contract.md#decisions))
- [ ] `--ui`: force the interactive UI; with no usable terminal write nothing to stdout, print `yomi: no terminal available` on stderr and exit 3 (the automatic plain fallback stays exit 0); `--ui` together with `--plain` is a usage error, exit 2
- [ ] Themes: light, dark, auto
- [ ] `--width N`
- [ ] Line numbers, off by default, toggled with a key
- [ ] Links list
- [ ] Follow relative `.md` links with back / forward history

**Verify:** `ctest -L unit` (link resolution, history, theme and width handling, line numbers, `--ui` parsing and its exit 3 path against `chakai_fake` failing the controlling-terminal open, `--ui` with `--plain` -> exit 2); `ctest -L integration` (`cmd | yomi` in a pty as controlling terminal with stdin from a pipe, stdout to a pipe or a terminal; `yomi f.md | cat` and `setsid yomi f.md` exit 0 with the plain bytes; `setsid yomi --ui f.md` writes nothing to stdout, exact stderr `yomi: no terminal available`, exit 3); manual `printf '# hi\n' | yomi`.

**Requires:** the M0 set with Chakai >= v0.3.1 (not yet released): its controlling-terminal option (`chakai_run_ex`, whose options also carry the start-up command) is what lets `cmd | yomi` and `--ui` work, and it needs Kuchi >= v0.2.0 (reached through Chakai; Yomi does not call Kuchi). The v0.3.1 tag exists only after Chakai ships it; until then M1 cannot be tagged and its dev pin is `CHAKAI_TAG=main`. M0 stays on Chakai >= v0.3.0.

### M2 - Outline, search, browser (release: v0.3.0)
**Goal:** move around long documents and whole directories quickly.

**Deliverables:**
- [ ] Outline (table of contents) pane or overlay with jump to heading
- [ ] Incremental search with highlight (`/`, `n`, `N`)
- [ ] Directory browser listing Markdown files
- [ ] Mouse wheel scrolling, when the runtime has mouse

**Verify:** `ctest -L unit` (outline built from the heading structure, search matching across wrapped lines and wide characters, browser listing from a temporary directory); `ctest -L integration` (search and outline keys in a pty).

**Requires:** the M1 set (Chakai >= v0.3.1); the mouse item needs mouse events from the runtime (Chakai / Kuchi: TBD, not documented today).

### M3 - Hardening, config, man page (release: v0.4.0)
**Goal:** Yomi survives huge and hostile input and leaves the terminal usable whatever happens.

**Deliverables:**
- [ ] Huge files: size and line caps, no quadratic behavior, bounded memory
- [ ] Soak run (long scroll / resize / search sessions) without growth or leaks
- [ ] Fuzzing of untrusted Markdown through the whole pipeline (in-repo mutation harness under ASan + UBSan)
- [ ] Terminal-restore guarantees checked on every exit path and fatal signals
- [ ] Config file
- [ ] Man page

**Verify:** `ctest -L unit` (limits, config parsing); the soak and fuzz targets run in Podman under ASan + UBSan; `ctest -L integration --repeat until-fail:30` without a failure.

**Requires:** the M1 set (Chakai >= v0.3.1).

**Exit:** the success metrics below are measurable and met.

---

## Suggested start

Guidance, not a requirement: the work waits on Shiori. Until `Shiori >= v0.2.0` exists,
argument parsing, the plain output path, the viewer model and the fakes can be built against
`SHIORI_TAG=main`; the first tag should wait for the Shiori tag.

---

## Success metrics

1. `yomi README.md` is comfortable for everyday reading: scroll, resize, quit, with no flicker.
2. The terminal is usable after every exit, including a fatal signal and a closed input.
3. No byte of a document can inject an escape sequence into the terminal or stdout.
4. `cmd | yomi` and `yomi f.md | cat` both do something sensible without hanging.
5. A very large file (target: tens of MiB) opens without exhausting memory or freezing the
   UI; the exact limits are decided in M3.
6. Yomi never writes a file.

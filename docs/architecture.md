# Yomi - Architecture

Everything here is **planned**; no code exists yet. File names may change when the first code
lands.

## Layout

```text
Yomi/
  include/yomi/yomi.h           shared internal API: version, exit codes, argument parsing, viewer model
  src/
    main.c                      entry point: argv -> yomi_run(); exit code mapping
    args.c                      command-line parsing (pure)
    input.c                     bounded read of a file / stdin into memory (the only file I/O)
    text.c                      neutralise untrusted text; Kuchi level -> Irodori level
    doc.c                       Shiori call: bytes + width -> styled lines, links, headings; re-wrap on resize
    plain.c                     plain output: styled lines -> text without escape sequences
    viewer.c                    viewer model (pure): keys -> scroll / quit / mode changes; Ishidatami viewport
    program.c                   the Chakai program: init command (load), update, view
    links.c, history.c          (M1) link list, relative path resolution, back / forward stack
    theme.c                     (M1) light / dark / auto -> Irodori styles
    outline.c, search.c         (M2) heading list; incremental search over wrapped lines
    browser.c                   (M2) directory listing of Markdown files
    config.c                    (M3) config file parsing
  cmake/Dependencies.cmake      FetchContent pins: IRODORI_TAG, KUCHI_TAG, SHIORI_TAG, ISHIDATAMI_TAG, CHAKAI_TAG
  tests/
    yomi_test.h                 tiny test helper (each test is its own CTest case)
    fakes/chakai_fake.{c,h}     scripted messages in, captured last frame out
    fakes/shiori_fake.{c,h}     tiny renderer for the subset of Shiori's header Yomi uses
    test_*.c                    label `unit`
    pty_harness.h, test_*_pty.c label `integration`: the real binary in a pty (Linux)
  docs/                         contract.md, relations.md, ...
  CMakeLists.txt, CHANGELOG.md, CONTRIBUTING.md, Containerfile, .gitignore, README.md
```

Targets: `yomi` (the executable, alias `Yomi::yomi`) and the internal static library `yomi_core`
(everything but `main()`). Only upstream headers come from the fetched repos; fakes replace
behavior, never headers. Dependencies: [relations.md#requires](relations.md#requires).

## Data flow

```text
argv ──► args.c ──► YomiArgs ──► input.c ──► bytes
                                   │
                                   ▼
                  doc.c: Shiori (bytes, width, theme) ──► styled lines + links + headings
                                   │
              ┌────────────────────┴───────────────────┐
              ▼ UI mode                                ▼ plain mode (--plain / no terminal)
   program.c (Chakai program)                     plain.c ──► stdout
     init cmd: load + render first document
     update: key / resize msg ──► viewer.c (scroll, links, search ...)
     view:   Ishidatami viewport over the lines ──► Irodori styles ──► frame
```

- **Load in the init command**, so the first frame is drawn with the document already rendered
  (Chakai v0.3.0 start-up command).
- **Resize** re-runs the Shiori render at the new width and maps the old top line to the new
  position through the source line it came from.
- **The viewer model is pure**: keys in, state out. That is what the unit tests drive, through
  `chakai_fake`, with `shiori_fake` as the renderer.
- **Plain mode** shares the render step with the UI, so what is printed is what would be shown,
  minus styling. The automatic fallback to plain mode exits 0; only `--ui` (M1) turns "no usable
  terminal" into exit 3 with nothing on stdout ([contract.md](contract.md#decisions)).
- **The terminal is opened by Chakai**, including the controlling terminal for pager mode (M1,
  Chakai's `chakai_run_ex`); Yomi never calls Kuchi.

## Best approaches

1. **Read-only, one run** - open -> render -> show -> restore -> exit. No state on disk.
2. **Do not parse Markdown here** - the document structure comes from Shiori; Yomi lays it out,
   scrolls it and navigates it.
3. **Sanitize at the boundary** - every string from a document is neutralised before it can
   reach the terminal (see [security.md](security.md)); app code never spells an escape sequence.
4. **Keep the model pure** - side effects only in `main`, `input.c` and the Chakai program.
5. **Bound everything** - input size, lines, history depth, search state (M3 sets the numbers).
6. **Plain mode is a first-class path**, not an afterthought: scripts, CI and screen readers use
   it.
7. **Small keymap, boring argv** - GNU-ish flags, letter keys (`j`/`k`/`g`/`G`) next to the arrow keys.

## Tradeoffs

| Topic | Tradeoff |
|-------|----------|
| Re-render on resize vs wrap lines locally | Re-render keeps Shiori the single source of layout but costs time on huge files; may need caching in M3 |
| Whole file in memory vs streaming | Simple and fast scrolling vs memory on huge files; M3 sets a cap, streaming is not planned |
| Pager mode: a Chakai option (decided) vs Yomi calling Kuchi | Yomi stays a Chakai-only consumer and Kuchi stays transitive, at the cost of waiting for a new Chakai tag before M1 ([contract.md](contract.md#decisions)) |
| Exit 0 on automatic plain fallback, exit 3 only for `--ui` (decided) | Pipelines such as `yomi f.md \| grep x` see the real status; a script that must know the UI ran passes `--ui` |
| Outline as a pane vs an overlay | Pane keeps context but costs width on narrow terminals; undecided |
| Real Shiori vs `shiori_fake` in unit tests | Fake tests Yomi's logic deterministically; real Shiori is exercised in `integration` |

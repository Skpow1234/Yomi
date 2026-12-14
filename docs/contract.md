# Yomi - Contract

Yomi ships one executable, `yomi`. Its user-facing contract is the **CLI**: arguments, keymap,
the stdout/stderr rules and exit codes. Nothing is implemented yet; this document is the plan
the first code must follow, and every part of it is `experimental`.

## Public headers

| Header | Purpose | Stability |
|--------|---------|-----------|
| *(none - the CLI is the public surface)* | the `yomi` executable | `experimental` (see [API stability](#api-stability)) |
| `yomi/yomi.h` (planned: `include/yomi/yomi.h`) | Shared code used by the executable and by the unit tests: version macros, exit codes, argument parsing, the viewer model | `internal` unless docs say otherwise |

Layout: [architecture.md](architecture.md). The CLI is specified in [CLI](#cli) below.

---

## Versioning

- **0.x policy:** all releases are 0.x until v1.0.0; a minor bump MAY break the CLI, the keymap
  or the optional header.
- **Tag scheme:** M0 -> v0.1.0, M1 -> v0.2.0, M2 -> v0.3.0, M3 -> v0.4.0.
- **Patch releases (0.x.y):** a release that changes no CLI behavior (arguments, keymap, exit
  codes, stdout/stderr rules) is a patch bump of the current minor: a dependency bump, an
  internal refactor or a fix. Exact rendered bytes are not part of the contract; they depend on
  Shiori and Irodori, and a patch release that shifts them says so in the changelog.
- **v1.0.0:** the success metrics in [milestones.md](milestones.md#success-metrics) are met and
  the contract is declared stable.
- **Version macros:** `YOMI_VERSION_MAJOR`, `YOMI_VERSION_MINOR`, `YOMI_VERSION_PATCH` in
  `yomi/yomi.h` (checked against `project(VERSION)` at configure time); `yomi --version` (alias
  `-V`) prints `yomi <major>.<minor>.<patch>` on stdout.
- **Targets:** the executable `yomi` (alias `Yomi::yomi`), installed to `bin/`. The static
  library `yomi_core` behind it (everything except `main()`, linked by the unit tests) is
  internal: not installed and not exported.
- **Pinning:** anyone who builds or installs Yomi from source pins an exact tag.
- **Upgrade flow:** tag the upstream first (Irodori, Kuchi, Shiori, Ishidatami, Chakai), then
  bump the `<DEP>_TAG` variables here (`IRODORI_TAG`, `KUCHI_TAG`, `SHIORI_TAG`,
  `ISHIDATAMI_TAG`, `CHAKAI_TAG`), then tag Yomi.

---

## API stability

| API group | Status | Notes |
|-----------|--------|-------|
| CLI: `yomi [FILE\|DIR\|-]`, `--plain`, `--help`, `--version` | `experimental` | M0 (file only); intent is `stable`, called `experimental` until v1.0.0 |
| CLI: `--theme`, `--width`, `--ui`, stdin / `-` | `experimental` | M1; before M1 each fails with exit 2, `not supported yet` |
| CLI: directory argument | `experimental` | M2 |
| Keymap | `experimental` | Grows per milestone; existing keys are not meant to change, but may before v1.0.0 |
| stdout/stderr contract (UI never on stdout; plain text only in plain mode) | `experimental` | **stable-intent**: intended to be frozen early |
| Exit codes (0 ok, 2 usage, 3 no terminal, 4 I/O error) | `experimental` | **stable-intent**: intended to be frozen early; the automatic plain fallback exits 0 and exit 3 is reserved for `--ui` (see [Decisions](#decisions)) |
| Config file (M3) and man page | `experimental` | Format not decided, see Open items |
| `yomi/yomi.h` (shared parsing, version macros) | `internal` | Not a supported API |

---

## CLI

```text
yomi [FILE | DIR | -] [--theme light|dark|auto] [--width N] [--plain | --ui]
yomi --help | -h
yomi --version | -V
```

| Argument / option | Since | Meaning |
|-------------------|-------|---------|
| `FILE` | M0 | A Markdown file to open. A regular file only. At most one positional argument. |
| `DIR` | M2 | Open the directory browser listing the Markdown files in the directory. Before M2: exit 2, `yomi: directories are not supported yet`. |
| `-` | M1 | Read the document from stdin (pager mode). Before M1: exit 2, `yomi: reading stdin is not supported yet`. |
| *(no argument)* | M1 | Same as `-` when stdin is not a terminal; when stdin is a terminal: usage error (exit 2). Before M1: usage error. |
| `--plain` | M0 | Do not start the UI: write the rendered text to stdout (no escape sequences) and exit 0. |
| `--ui` | M1 | Force the interactive UI. If no usable terminal exists: write **nothing** to stdout, print `yomi: no terminal available` on stderr and exit 3. A *usable terminal* is one whose controlling terminal can be opened read/write and reports a non-zero size; stdout being a pipe does not matter (see [Decisions](#decisions)). Cannot be combined with `--plain`: that is a usage error, exit 2. Before M1: exit 2, `yomi: --ui is not supported yet`. |
| `--theme light\|dark\|auto` | M1 | Colour theme; default `auto`. Values are case-sensitive. At most once. |
| `--width N` | M1 | Wrap at N columns (a positive integer); the effective width is the smaller of N and the terminal width. In plain mode N is the output width (default 80). At most once. |
| `-h`, `--help` | M0 | Help on stdout, exit 0. |
| `-V`, `--version` | M0 | `yomi <major>.<minor>.<patch>` on stdout, exit 0. |
| `--` | M0 | Ends option parsing, so a file name may start with `-`. |

Options are processed left to right; the first error wins, and `--help` seen before an error wins
over later arguments. Options that are not available yet fail with exit 2 and a `not supported
yet` message, as above. There is no flag for line numbers: they are off by default and toggled
with a key (M1). Config-file options (M3) are not part of this grammar yet.

### Keymap

The viewer reads keys through the runtime. Ctrl+C is a *key* here (the terminal is in raw mode),
not a signal.

| Key | Since | Action |
|-----|-------|--------|
| Down, `j`, Enter | M0 | Scroll one line down |
| Up, `k` | M0 | Scroll one line up |
| PgDn, Space, `f` | M0 | Scroll one page down |
| PgUp, `b` | M0 | Scroll one page up |
| Ctrl+D / Ctrl+U | M0 | Scroll half a page down / up |
| Home, `g` | M0 | Go to the top |
| End, `G` | M0 | Go to the bottom |
| `q`, Esc, Ctrl+C | M0 | Quit (exit 0) |
| *(resize)* | M0 | Re-render and re-wrap to the new size; the top line is kept as well as possible |
| `l` | M1 | Show / hide the links list |
| Tab / Shift+Tab | M1 | In the links list: next / previous link |
| Enter (in the links list) | M1 | Follow the selected link: a relative `.md` path opens that file; anything else is shown but not opened |
| Backspace, Alt+Left | M1 | Back in history |
| Alt+Right | M1 | Forward in history |
| `#` | M1 | Toggle line numbers |
| `o` | M2 | Show / hide the outline; Up/Down select, Enter jumps to the heading |
| `/` | M2 | Start an incremental search; Enter keeps the highlight, Esc cancels |
| `n`, `N` | M2 | Next / previous match |
| Mouse wheel | M2 | Scroll, only if the runtime delivers mouse events (see Open items) |
| Enter / Backspace in the browser | M2 | Open the selected file / go up one directory |

Any other key is ignored. Keys that need a feature of a later milestone are ignored until it
exists.

### Exit codes

| Code | Name | When |
|------|------|------|
| `0` | ok | The user quit, plain output was written (`--plain` or the automatic plain fallback), or `--help` / `--version` |
| `2` | usage | Bad command line (unknown option, missing or duplicate value, more than one positional argument, `--ui` together with `--plain`, an option or argument form not supported yet); nothing touches the terminal |
| `3` | no terminal | Only with `--ui` (M1): the UI was explicitly demanded but there is no usable terminal. Nothing is written to stdout; stderr gets `yomi: no terminal available`. The automatic plain fallback never exits 3 and neither does `--plain`. Before M1 `--ui` is a usage error (exit 2), so exit 3 cannot happen in M0 |
| `4` | I/O error | The input cannot be read (missing, not a regular file, permission, too large, read error), or the output cannot be written (closed pipe, full disk), or another terminal failure after startup |

Exit 1 is not used. The automatic plain fallback (stdout is not a terminal, or there is no terminal
at all) writes the rendered text and exits 0, because the user got what they asked for:
`yomi f.md | grep x` returns grep's status path, not 3 (see [Decisions](#decisions)).

### Streams and the terminal

- **stdout:** nothing in UI mode, ever, except `--help` / `--version` text. No escape sequence
  or UI byte reaches stdout. In plain mode (`--plain`, or the automatic fallback; both exit 0) stdout
  carries exactly the rendered document: UTF-8 text, wrapped to the width, **no escape sequences,
  no colour**. If stdout cannot be written the exit code is `4`. When `--ui` fails (exit 3) stdout
  stays empty.
- **stdin:** the document in pager mode (M1) and never anything else; keys never come from
  stdin.
- **stderr:** error messages only (`yomi: <message>`), written after the terminal has been
  restored.
- **UI:** drawn through the runtime on the **alternate screen** of the terminal, leaving no trace
  on the normal screen. Colours follow the capability level (`NO_COLOR` gives plain styling).
- **Restore:** the terminal is restored on every path (quit, error, resize failure, input
  closed) and by the runtime's signal handling for fatal signals. A real `SIGINT` / `SIGTERM`
  restores the terminal, then the process dies by that signal.
- **Document text is data:** control characters, escape sequences and invalid UTF-8 from a
  document, a link target or a file name are neutralised before anything is drawn or printed (see
  [security.md](security.md)).

### Where the UI is drawn

| Situation | M0 (v0.1.0) | M1 and later |
|-----------|-------------|--------------|
| stdin and stdout are terminals, `yomi FILE` | UI | UI |
| stdout is a pipe or file, `yomi FILE` | plain text on stdout, exit 0 | plain text on stdout, exit 0 |
| `--plain`, anything | plain text on stdout, exit 0 | plain text on stdout, exit 0 |
| `cmd \| yomi` (stdin is a pipe, stdout a terminal) | exit 2 (not supported yet) | UI on the **controlling terminal**, document from stdin |
| `cmd \| yomi \| other` (stdin and stdout are pipes) | exit 2 (not supported yet) | plain text of the stdin document on stdout, exit 0 |
| no controlling terminal at all (daemon, `setsid`, most CI) | plain text on stdout, exit 0 | plain text on stdout, exit 0 |
| `--ui` with a usable terminal | exit 2 (not supported yet) | UI |
| `--ui` with no usable terminal | exit 2 (not supported yet) | nothing on stdout, `yomi: no terminal available` on stderr, exit 3 |
| `--ui` together with `--plain` | exit 2 (`--ui` not supported yet) | exit 2 (usage error) |

M0 relies on the runtime opening the terminal itself, which needs stdin and stdout to be
terminals. Pager mode and `--ui` need Chakai's controlling-terminal option (`ChakaiOptions` /
`chakai_run_ex`, experimental; in Chakai v0.3.1, not yet released), which opens
the controlling terminal through Kuchi >= v0.2.0; see [Decisions](#decisions).

---

## Conventions

- **Symbol prefix:** `yomi_` for any symbol in the shared header; internal modules are
  `static` or prefixed per module.
- **Ownership/lifetime:** one invocation is one run: read input -> render -> show -> restore ->
  exit. The document, the rendered lines and the history are owned by the viewer model and
  freed before exit; Shiori's output is borrowed only for as long as Shiori documents.
- **Error handling:** exit codes as above; every failure path restores the terminal first and
  writes one `yomi: ...` line to stderr.
- **Read-only:** Yomi never creates, modifies or deletes a file (the config file in M3 is read
  only).
- **Thread safety:** single-threaded; no guarantees for the shared header.
- **No hidden global state / console I/O in library code:** only `main` and the Chakai program
  touch the terminal, through the runtime; parsing, loading and the viewer model do no I/O of
  their own except reading the input file.
- **Static library only:** source compatibility, no ABI promise.

---

## Compatibility

Works with (mirrors [relations.md#requires](relations.md#requires)):

| Dependency | Kind | Min version |
|------------|------|-------------|
| Chakai | hard | v0.3.0 for M0; M1 (pager mode, `--ui`): v0.3.1 (not yet released; M1 cannot be tagged before it exists, dev pin `main`) |
| Ishidatami | hard | v0.3.0 |
| Shiori | hard | v0.2.0 (TBD, not released) |
| Irodori | hard | v0.3.0 |
| Kuchi | transitive | v0.3.0 via Chakai (Chakai's controlling-terminal mode needs Kuchi >= v0.2.0); Yomi never links or calls Kuchi directly |

Per-release notes: see `CHANGELOG.md`.

---

## Decisions

Made by the project owner; all stay `experimental` until v1.0.0 like the rest of the CLI.

- **The automatic plain fallback exits 0; exit 3 is for `--ui`.** When stdout is not a terminal,
  or there is no terminal at all, Yomi writes the rendered text to stdout and exits 0: the user got
  what they asked for, and `yomi f.md | grep x` returns grep's status path instead of 3. Exit 3
  ("no terminal") is reserved for the explicit option `--ui` (M1; force the interactive UI): if no
  usable terminal exists, Yomi writes nothing to stdout, prints `yomi: no terminal available` on
  stderr and exits 3. Before M1, `--ui` fails with exit 2 (`yomi: --ui is not supported yet`) like
  the other future options. A script that needs to know the UI really ran uses `--ui`.
- **Pager mode is a Chakai option; Yomi does not link Kuchi.** Chakai v0.3.0 opens the terminal
  with `kuchi_open`, which needs stdin and stdout to be terminals, so `cmd | yomi` cannot work
  with it.   Chakai gains the option (experimental; the shape is in
  Chakai/docs/contract.md) as the additive patch release **Chakai v0.3.1**: an options struct
  (`ChakaiOptions`) with a terminal-mode field (default = `kuchi_open` semantics; controlling-tty =
  open the controlling terminal through Kuchi's `kuchi_open_ex`, which needs Kuchi >= v0.2.0) and the
  start-up command, and a new entry point (`chakai_run_ex(app, &options)`), so Yomi passes its initial
  command together with the terminal mode; `chakai_run` and `chakai_run_with_init_cmd` stay unchanged.
  Failure to get a controlling terminal is an error returned to Yomi (Chakai does not exit the
  process), which Yomi maps to exit 3 under `--ui` and to the plain fallback otherwise. Kuchi
  stays a transitive dependency, so terminal access goes only through Chakai. Yomi M1 therefore
  requires `Chakai >= v0.3.1`. That tag is **not yet released** and exists only after Chakai ships
  it, so until then Yomi M1 cannot be tagged and its dev pin is `CHAKAI_TAG=main`
  ([development.md](development.md#dependencies)); M0 is unaffected and keeps `Chakai >= v0.3.0`.
- **`--ui` together with `--plain` is a usage error (exit 2).** The two options contradict each
  other (force the UI versus never start it), so Yomi rejects the combination during argument
  parsing with a `yomi: ...` message on stderr; nothing touches the terminal.
- **"Usable terminal" for `--ui`.** The controlling terminal can be opened read/write and it
  reports a non-zero size. Stdout being a pipe does not matter for `--ui`: the UI is drawn on the
  controlling terminal and nothing is written to stdout. If the terminal cannot be opened or
  reports a zero size, `--ui` writes nothing to stdout, prints `yomi: no terminal available` on
  stderr and exits 3. The M1 pty tests verify it.

---

## Open items

Contract-level things NOT yet decided:

- **Chakai's controlling-terminal option (blocking M1):** the approach and the release (Chakai
  v0.3.1) are decided (see Decisions) but not released: the names `ChakaiOptions` /
  `chakai_run_ex` are provisional (Chakai's open item), and a Chakai run on a terminal opened this
  way has never been exercised. Until v0.3.1 is tagged and verified, M1 pager mode and `--ui`
  cannot be promised.
- **Shiori API:** Shiori >= v0.2.0 is not released. The functions Yomi calls (render to styled
  lines at a width, link list, heading structure) and their types are decided by Shiori; Yomi's
  `shiori_fake` and the Requires row stay `TBD` until then.
- **No-argument behavior on a terminal:** exit 2 with usage is proposed; a file picker for the
  current directory is the alternative (it overlaps M2).
- **Theme `auto`:** how light vs dark is detected (a terminal query is unreliable and slow; an
  environment hint is not universal). Proposal: dark when undetectable.
- **Limits:** the maximum input size, maximum line length and maximum rendered lines (M3
  hardening), the `--width` range, and the default plain width are not decided.
- **Link policy:** following relative `.md` links that leave the starting directory (`../x.md`),
  symbolic links, links with a fragment (`#heading`), and links with a scheme (`http:`, `file:`).
  Proposal: only scheme-less relative paths to regular files, fragments jump to the heading, all
  else shown but never opened.
- **Mouse:** the wheel is M2 only if Chakai / Kuchi deliver mouse events by then; neither
  documents mouse input today.
- **Config file (M3):** location, format, which options it can set, precedence against the
  command line, and whether a `--config` option exists.
- **Man page (M3):** how it is produced and installed.
- **Windows:** whether Yomi supports native Windows at all in v0.x (the plain mode would; the UI
  depends on the Windows backend of Kuchi, which is compile-checked only).
- **Line-number toggle:** `#` is proposed; line numbers refer to source or rendered lines is
  undecided.

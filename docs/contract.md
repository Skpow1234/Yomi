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
| CLI: `--theme`, `--width`, stdin / `-` | `experimental` | M1 |
| CLI: directory argument | `experimental` | M2 |
| Keymap | `experimental` | Grows per milestone; existing keys are not meant to change, but may before v1.0.0 |
| stdout/stderr contract (UI never on stdout; plain text only in plain mode) | `experimental` | **stable-intent**: intended to be frozen early |
| Exit codes (0 ok, 2 usage, 3 no terminal, 4 I/O error) | `experimental` | **stable-intent**: intended to be frozen early |
| Config file (M3) and man page | `experimental` | Format not decided, see Open items |
| `yomi/yomi.h` (shared parsing, version macros) | `internal` | Not a supported API |

---

## CLI

```text
yomi [FILE | DIR | -] [--theme light|dark|auto] [--width N] [--plain]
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
| `0` | ok | The user quit, `--plain` output was written, or `--help` / `--version` |
| `2` | usage | Bad command line (unknown option, missing or duplicate value, more than one positional argument, an option or argument form not supported yet); nothing touches the terminal |
| `3` | no terminal | The UI was wanted but there is no usable terminal (no controlling terminal, or stdout is not a terminal), so Yomi fell back to plain rendering: the rendered text **was written to stdout** and the exit code tells a script that the UI never ran. `--plain` never exits 3 |
| `4` | I/O error | The input cannot be read (missing, not a regular file, permission, too large, read error), or the output cannot be written (closed pipe, full disk), or another terminal failure after startup |

Exit 1 is not used. Exit code `3` after a successful plain fallback is a deliberate, still-open
choice (see Open items).

### Streams and the terminal

- **stdout:** nothing in UI mode, ever, except `--help` / `--version` text. No escape sequence
  or UI byte reaches stdout. In plain mode (`--plain`, or the automatic fallback) stdout carries
  exactly the rendered document: UTF-8 text, wrapped to the width, **no escape sequences, no
  colour**. If stdout cannot be written the exit code is `4`.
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
| stdout is a pipe or file, `yomi FILE` | plain text on stdout, exit 3 | plain text on stdout, exit 3 |
| `--plain`, anything | plain text on stdout, exit 0 | plain text on stdout, exit 0 |
| `cmd \| yomi` (stdin is a pipe, stdout a terminal) | exit 2 (not supported yet) | UI on the **controlling terminal**, document from stdin |
| no controlling terminal at all (daemon, `setsid`, most CI) | plain text on stdout, exit 3 | plain text on stdout, exit 3 |

M0 relies on the runtime opening the terminal itself, which needs stdin and stdout to be
terminals. Pager mode needs the controlling-terminal open of Kuchi v0.2.0
(`KUCHI_OPEN_CONTROLLING_TTY`) and cannot ship until the open item below is resolved.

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
| Chakai | hard | v0.3.0 |
| Ishidatami | hard | v0.3.0 |
| Shiori | hard | v0.2.0 (TBD, not released) |
| Irodori | hard | v0.3.0 |
| Kuchi | transitive | v0.3.0 via Chakai (v0.2.0 floor for pager mode) |

Per-release notes: see `CHANGELOG.md`.

---

## Open items

Contract-level things NOT yet decided:

- **Opening the controlling terminal for pager mode (blocking M1):** Chakai v0.3.0 opens the
  terminal itself with `kuchi_open` (stdin and stdout must be terminals) when given no terminal,
  and uses a terminal the caller opened otherwise. `cmd | yomi` has a pipe on stdin, so Chakai's
  own open fails. Options: (a) Yomi calls `kuchi_open_ex` with `KUCHI_OPEN_CONTROLLING_TTY` and
  passes the terminal to Chakai (makes Kuchi a direct dependency and contradicts the rule used
  elsewhere that terminal access goes only through Chakai); (b) Chakai gains an option or a new
  entry point that opens the controlling terminal. Neither is decided; neither is verified (a
  Chakai run on a terminal opened that way has never been exercised). Until resolved, M1 pager
  mode cannot be promised.
- **Shiori API:** Shiori >= v0.2.0 is not released. The functions Yomi calls (render to styled
  lines at a width, link list, heading structure) and their types are decided by Shiori; Yomi's
  `shiori_fake` and the Requires row stay `TBD` until then.
- **Exit 3 after a plain fallback:** the automatic fallback writes the text and exits 3 so a
  script can tell the UI never ran; the alternative is exit 0 (as `--plain`) and exit 3 only when
  nothing could be shown. Pipelines such as `yomi f.md | grep x` see 3 under the current choice.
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

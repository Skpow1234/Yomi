# Yomi - Security notes

## Security notes

A Markdown file or a stream piped into `yomi` is **untrusted input**. The main risks are
terminal escape injection, resource exhaustion and unsafe link handling.

- **Escape injection:** document text, link text, link targets, image alt text, code blocks, file
  names and titles can all contain ESC, other C0 / C1 controls and invalid UTF-8. Everything that
  reaches the terminal or stdout is neutralised first (each bad byte becomes one visible
  placeholder column) so a document cannot move the cursor, change the title, set a clipboard,
  or start another mode. Only Yomi's own styling produces escape sequences, and only through
  Irodori / the runtime, never by spelling them in app code. Plain output contains none at all.
- **Raw HTML in Markdown:** shown as inert text or dropped (Shiori's decision); never
  interpreted.
- **Resource limits (M3):** caps on the input size, line length and number of rendered lines,
  bounded memory for history, search and the outline, and no quadratic behavior on long lines,
  deep nesting or many links. Values are open items in [contract.md](contract.md#open-items).
- **Links are never executed:** Yomi never runs a program, opens a browser or uses a URL scheme
  handler. It only opens local, scheme-less relative paths that point to regular Markdown files
  (policy details are an open item); everything else is displayed and nothing more. No network
  access.
- **Read-only:** Yomi writes no file. Features that would (export, bookmarks) are opt-in
  backlog items in [roadmap.md](roadmap.md).
- **Clipboard (backlog):** copying with the OSC 52 sequence would be opt-in and off by default,
  size-capped, and never triggered by document content.
- **Terminal state:** the terminal is restored on every exit path and on fatal signals; a
  crash must not leave the terminal in raw mode or on the alternate screen. Guarantees are
  tested in M3.
- **Format strings:** document text and file names are data, never a format string.
- **Stdin:** in pager mode a never-ending or huge stream is bounded by the same input cap and
  must not hang the UI before the first screen.
- **Terminal queries:** Yomi sends no terminal queries whose reply could be forged by a
  document; theme `auto` must not rely on one.

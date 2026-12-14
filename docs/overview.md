# Yomi

**読み** — *reading*

**Yomi** is a terminal Markdown reader and pager written in C17. You give it a file, a
directory or standard input; it renders the Markdown into styled lines and lets you scroll,
search and follow links without leaving the terminal. It is one executable (`yomi`) built on
the Chakai Stack: Shiori turns Markdown into styled lines, an Ishidatami viewport scrolls them,
and Chakai runs the program loop.

Yomi is an independent repo: clone it alone, build it and run its unit tests; upstream
dependencies are fetched automatically and the executable is released by tag (see
[contract.md](contract.md) and [development.md](development.md)).

---

## What we are building

A **read-only document viewer** that:

1. Opens one Markdown file (later a directory, or stdin as a pager)
2. Renders it with **Shiori** into styled, width-aware lines
3. Scrolls it in an **Ishidatami** viewport, re-wrapping on resize
4. Runs as a **Chakai** program, with colours degraded by **Irodori**
5. Falls back to plain rendered text on stdout when there is no terminal

### In scope (v1; required upstream versions: see [relations.md#requires](relations.md#requires))

| Area | Details |
|------|---------|
| Input | One file; stdin (pager mode, `cmd \| yomi`); a directory of Markdown files |
| Rendering | Whatever Shiori supports: headings, emphasis, lists, quotes, code blocks, links, tables as far as Shiori goes |
| Navigation | Arrows, PgUp/PgDn, Home/End, letter keys (`j`/`k`); outline jump; incremental search |
| Links | Links list; follow relative `.md` links with back / forward history |
| Look | Light / dark / auto theme, width option, line numbers (off by default) |
| Non-tty | Plain rendered text on stdout, exit 0 (`--plain`, or automatic when no terminal); `--ui` forces the UI and exits 3 without a terminal |
| Robustness | Huge files, hostile Markdown, terminal always restored |

### Out of scope (early)

- Editing, saving or writing any file (Yomi is read-only)
- A Markdown parser of its own (that is Shiori's job)
- Network access (remote URLs are an open question, see [roadmap.md](roadmap.md))
- Executing anything found in a document (links are only opened as local Markdown files)
- A parallel input stack that bypasses Chakai
- Rendering images (placeholders only, later)

---

## Summary

| Question | Answer |
|----------|--------|
| What is Yomi? | A **terminal Markdown reader / pager**: the `yomi` executable |
| Requires? | See [relations.md#requires](relations.md#requires) |
| MVP? | Open one file, render, scroll, quit, re-wrap on resize, plain fallback |
| Must not? | Write files, execute document content, emit raw escape sequences from document text |

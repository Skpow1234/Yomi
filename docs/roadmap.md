# Yomi - Roadmap

Backlog beyond M3. These are ideas, **not scheduled and not promises**; the committed plan is
[milestones.md](milestones.md). An item moves into a milestone only when it is written there.

| Idea | Notes |
|------|-------|
| Live reload on file change | Re-render when the open file changes; needs a watch or a poll tick (Chakai ticks exist); keep the scroll position |
| Bookmarks | Remember positions in a document; needs somewhere to store them, which conflicts with "never writes a file", so it needs an explicit decision |
| Fuzzy file finder | Find a Markdown file by typing part of its name; builds on the directory browser |
| Multi-file tabs | Several open documents at once; history already covers sequential reading |
| Export rendered output | Write the rendered text, or ANSI-styled text, to a file; the first feature that would write a file, so opt-in and explicit. No HTML |
| Copy selection | Copy to the clipboard with the OSC 52 terminal sequence; opt-in only, off by default, size-capped; needs a selection model |
| Image placeholders | Show alt text or a labelled box where an image is; never decode or fetch images |
| Syntax highlighting for code fences | Colour code blocks by language; needs a tokenizer, possibly its own repo; must stay bounded on huge blocks |
| Remote URLs | **Open question; network is out of scope for now.** Would need a transport, TLS, timeouts and a stricter threat model; probably a separate tool that pipes into Yomi |
| Keymap customization | User-defined keys in the config file; needs a stable list of named actions first |
| Accessibility plain mode | A mode with no colour, no box drawing and linear output suitable for screen readers; may reuse the plain renderer |

## Not planned

- Editing documents
- Executing code blocks or links
- Network access of any kind (until the remote-URL question is answered)

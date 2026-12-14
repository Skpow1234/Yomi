# Yomi - Relations

## Requires

| Dependency | Kind | Min version | Linked in | Used for |
|------------|------|-------------|-----------|----------|
| Chakai | hard | v0.3.0 (M0: runtime loop; message timestamps; `chakai_run_with_init_cmd` to load the first document) | core | Host loop, messages, view buffer, start-up command |
| Ishidatami | hard | v0.3.0 (M0: viewport; M1/M2: list for links, outline and directory browser; input for search) | core | Scrollable viewport, selectable lists, search prompt |
| Shiori | hard | v0.2.0 - **TBD, not released yet** (first usable version: lists, links and a structure API) | core | Markdown to styled lines, link list, heading structure |
| Irodori | hard | v0.3.0 (also reached through Chakai and Ishidatami) | core | Styling, themes, display width, truncation, colour degrade |
| Kuchi | transitive | v0.3.0 (reached through Chakai; v0.2.0 is the floor for pager mode: `kuchi_open_ex` with the controlling terminal - see Open items in [contract.md](contract.md#open-items)) | core (via Chakai) | Terminal open / restore, keys, present; the controlling-terminal open for `cmd \| yomi` |

Summary: **Requires Chakai >= v0.3.0, Ishidatami >= v0.3.0, Shiori >= v0.2.0 (TBD), Irodori >= v0.3.0**;
Kuchi is transitive via Chakai (>= v0.2.0 for stdin pager mode). Yomi has no optional dependencies.

Notes:

- Only the table above states dependencies authoritatively. Other docs point here.
- **Shiori is not released.** Until `Shiori >= v0.2.0` is tagged, `SHIORI_TAG` defaults to `main`
  (the bootstrap rule: temporary, switch to the tag as soon as it exists). Yomi M0 cannot be tagged
  before then. The exact Shiori functions Yomi uses are not decided here (see
  [contract.md](contract.md#open-items)); the docs never invent Shiori's API.
- **Kuchi is not used for anything in M0 except through Chakai.** Chakai v0.3.0 opens the terminal
  with `kuchi_open` (stdin and stdout must be terminals) when it is given no terminal, and uses a
  terminal the caller opened otherwise. Pager mode needs the controlling-terminal open of Kuchi
  v0.2.0; how Yomi gets it is an open item (call `kuchi_open_ex` itself and hand the terminal to
  Chakai, which would make Kuchi a direct dependency, or ask Chakai for an option). Not decided.
- Chakai v0.3.0 pins Kuchi v0.1.0 and Irodori v0.1.0 in its own `cmake/Dependencies.cmake`, and
  Ishidatami pins Chakai and Irodori. FetchContent keeps the first declaration, so Yomi declares
  Irodori, Kuchi and Shiori **before** Chakai and Ishidatami; Yomi's pins win and every package
  links one copy of each. Whether the transitive repos build against those newer pins is verified
  per release, not assumed.
- Irodori does not depend on Kuchi. Chakai (or Yomi) maps Kuchi's capability level to Irodori's
  own colour-level enum.
- Unit tests use real Ishidatami and Irodori (pure code), a fake Chakai driver and a fake Shiori
  renderer; see [development.md](development.md#standalone-mode).
- Tags follow the shared scheme M0 -> v0.1.0 ... M3 -> v0.4.0; consumers pin an exact tag. How
  upstream repos are fetched and pinned: [development.md](development.md#dependencies).

---

## Layering rules

| May depend on | Must not |
|---------------|----------|
| **Chakai**, **Ishidatami**, **Shiori**, **Irodori** (hard, see Requires) | Talk to the console directly: no raw escape-sequence spelling in app code, no ad-hoc blocking read loops |
| **Kuchi** only transitively through Chakai (a direct `kuchi_open_ex` call for pager mode is an open decision, see Requires notes) | Parse Markdown itself (that is Shiori's job) |
| | Write files, spawn processes or open network connections |
| | Redefine upstream headers (tests fake behavior, never headers) |

Yomi only knows its upstream (the Requires table). It has no consumers and makes no promises
about any.

---

## Place in the stack

```text
 shell scripts / a human at a prompt   (informational: run the executable)
                     │
                    Yomi   ← you are here  (the `yomi` executable)
          ╱        ╱     ╲         ╲
     Shiori  Ishidatami  Chakai   Irodori        ← upstream (see Requires)
   (Markdown)  (viewport,   │      (styling)
               list, input) │
                          Kuchi                  ← transitive, via Chakai
                                                   (kuchi_open_ex for pager mode: open item)
```

Upstream (what Yomi needs): Chakai, Ishidatami, Shiori, Irodori (hard); Kuchi transitively.
Downstream: none. People run `yomi`; no repo consumes it.

---

## Relation to other packages

| Package | Relationship |
|---------|----------------|
| **Chakai** | Upstream (hard): runtime loop, messages, start-up command |
| **Ishidatami** | Upstream (hard): viewport, list, input |
| **Shiori** | Upstream (hard, not released yet): Markdown to styled lines |
| **Irodori** | Upstream (hard): styling, width, truncation, colour degrade |
| **Kuchi** | Transitive via Chakai; pager mode needs v0.2.0's controlling-terminal open |
| **Kogatana** | Different product (scriptable prompts); no relationship |
| **Toi** | Different product (forms); no relationship |
| **Ryouiki**, **Todomari**, **Enpei** | No relationship |
| external scripts/apps (informational) | May run `yomi` as a pager; no promise made |

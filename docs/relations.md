# Yomi - Relations

## Requires

| Dependency | Kind | Min version | Linked in | Used for |
|------------|------|-------------|-----------|----------|
| Chakai | hard | v0.3.0 for M0 (runtime loop; message timestamps; `chakai_run_with_init_cmd` to load the first document); **M1: v0.3.1 (not yet released)**, the additive patch release with the controlling-terminal option (`ChakaiOptions` / `chakai_run_ex`, experimental; the options also carry the start-up command) that pager mode and `--ui` need | core | Host loop, messages, view buffer, start-up command, opening the controlling terminal |
| Ishidatami | hard | v0.3.0 (M0: viewport; M1/M2: list for links, outline and directory browser; input for search) | core | Scrollable viewport, selectable lists, search prompt |
| Shiori | hard | v0.2.0 - **TBD, not released yet** (first usable version: lists, links and a structure API) | core | Markdown to styled lines, link list, heading structure |
| Irodori | hard | v0.3.0 (also reached through Chakai and Ishidatami) | core | Styling, themes, display width, truncation, colour degrade |
| Kuchi | transitive | v0.3.0 (reached through Chakai; Chakai's controlling-terminal mode needs Kuchi >= v0.2.0, `kuchi_open_ex`; Yomi never calls Kuchi) | core (via Chakai) | Terminal open / restore, keys, present; the controlling-terminal open for `cmd \| yomi` happens inside Chakai |

Summary: **Requires Chakai >= v0.3.0 (M0) and >= v0.3.1 (M1, not yet released), Ishidatami >= v0.3.0,
Shiori >= v0.2.0 (TBD), Irodori >= v0.3.0**; Kuchi is transitive via Chakai only. Yomi has no
optional dependencies.

Notes:

- Only the table above states dependencies authoritatively. Other docs point here.
- **Shiori is not released.** Until `Shiori >= v0.2.0` is tagged, `SHIORI_TAG` defaults to `main`
  (the bootstrap rule: temporary, switch to the tag as soon as it exists). Yomi M0 cannot be tagged
  before then. The exact Shiori functions Yomi uses are not decided here (see
  [contract.md](contract.md#open-items)); the docs never invent Shiori's API.
- **Kuchi is only used through Chakai.** Chakai v0.3.0 opens the terminal with `kuchi_open`
  (stdin and stdout must be terminals), which is enough for M0 but not for `cmd | yomi`. Decision:
  Chakai gains an option to open the controlling terminal (`kuchi_open_ex`, Kuchi >= v0.2.0) and
  Yomi calls it from M1; Yomi does not link Kuchi and Kuchi stays transitive (see
  [contract.md](contract.md#decisions)). Chakai ships it as the additive patch release **v0.3.1**; that tag
  exists only after Chakai releases it, so until then Yomi M1 cannot be tagged and its dev pin is
  `CHAKAI_TAG=main`. M0 keeps Chakai >= v0.3.0.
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
| **Kuchi** only transitively through Chakai (never a direct call, including for pager mode) | Parse Markdown itself (that is Shiori's job) |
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
                                                   (Chakai opens the controlling terminal for pager mode)
```

Upstream (what Yomi needs): Chakai, Ishidatami, Shiori, Irodori (hard); Kuchi transitively.
Downstream: none. People run `yomi`; no repo consumes it.

---

## Relation to other packages

| Package | Relationship |
|---------|----------------|
| **Chakai** | Upstream (hard): runtime loop, messages, start-up command; from M1 its controlling-terminal option |
| **Ishidatami** | Upstream (hard): viewport, list, input |
| **Shiori** | Upstream (hard, not released yet): Markdown to styled lines |
| **Irodori** | Upstream (hard): styling, width, truncation, colour degrade |
| **Kuchi** | Transitive via Chakai only; Chakai's controlling-terminal mode needs Kuchi >= v0.2.0 |
| **Kogatana** | Different product (scriptable prompts); no relationship |
| **Toi** | Different product (forms); no relationship |
| **Ryouiki**, **Todomari**, **Enpei** | No relationship |
| external scripts/apps (informational) | May run `yomi` as a pager; no promise made |

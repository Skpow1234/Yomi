# Changelog

All notable changes to this project are documented here, in the style of
[Keep a Changelog](https://keepachangelog.com/). Versions follow the policy in
[docs/contract.md](docs/contract.md#versioning).

## [Unreleased]

- Initial documentation baseline.
- Docs: decisions recorded in `docs/contract.md`: the automatic plain fallback exits 0 and exit 3 is
  reserved for the new `--ui` option (M1); pager mode needs Chakai's controlling-terminal option
  (Chakai v0.3.1, not yet released), Yomi does not link Kuchi.
- Docs: decisions recorded: Yomi M1 requires `Chakai >= v0.3.1` (the additive patch release that ships the
  controlling-terminal option and also carries the start-up command, so Yomi passes its initial command together
  with the terminal mode); the tag exists only after Chakai ships it, so until then M1 cannot be tagged and its
  dev pin is `main`. M0 stays on Chakai >= v0.3.0. `--ui` together with `--plain` is a usage error (exit 2), and
  a "usable terminal" for `--ui` means the controlling terminal can be opened read/write and reports a non-zero
  size (stdout being a pipe does not matter).

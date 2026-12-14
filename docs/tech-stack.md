# Yomi - Tech stack

## Tech stack

| Choice | Recommendation |
|--------|----------------|
| Language | **C17** |
| Build | CMake; executable `yomi` plus an internal static library `yomi_core` (everything except `main()`, linked by the unit tests); upstream deps fetched by tag via FetchContent (see [development.md](development.md#dependencies)) |
| Deps | Fetched by git tag via CMake FetchContent (`cmake/Dependencies.cmake`); see [development.md](development.md#dependencies) |
| Requires | See [relations.md#requires](relations.md#requires) |
| Containers | Podman (Linux gcc image via `Containerfile`: `docker.io/library/gcc:15`, CMake, Ninja, gdb); see [development.md](development.md) |
| Platforms | Linux first (the UI and the pty tests); native Windows is an open question for the UI, plain mode should build anywhere (see [contract.md](contract.md#open-items)) |
| Test | CTest labels `unit` (fakes for Chakai and Shiori, no terminal) and `integration` (the real binary in a pseudo-terminal, Linux); an in-repo mutation fuzz harness under ASan + UBSan in M3 |
| Pack | One binary, `yomi`; a man page in M3 |

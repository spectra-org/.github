# Contributing

Thanks for looking. Spectra is pre-1.0 and has one maintainer, so small, focused changes land best; open an issue first for anything bigger.

## Set up
- Nix with flakes. In any repo, `nix develop` (or direnv: `.envrc` is `use flake`) gives the toolchain and installs the **prek** git hooks (pre-commit: format, whitespace, clippy on changed crates; pre-push: clippy and tests on the workspace, `nix flake check --no-build`).
- `nix develop -c cargo test --workspace`, `nix fmt`, `nix flake check` (what CI runs). `just` lists the common tasks.
- The shell: its [`tools/dev`](https://github.com/spectra-org/shell/blob/master/tools/dev) builds and runs the daemon, the shell and the app services in your session (stop any other desktop shell first); with `--watch` it rebuilds on change.
- A change across repos (an app and the kit, the shell and an app): `tools/workspace clone` puts every repo side by side, `tools/workspace link` links the shared QML and points Cargo at the checkouts, `tools/workspace nix flake check` builds against them. The dependency is released (tagged) first, then its dependents bump the tag. A pushed `v<x.y.z>` tag becomes a GitHub Release with that version's `CHANGELOG.md` section (the reusable [`.github/workflows/release.yml`](https://github.com/spectra-org/.github/blob/master/.github/workflows/release.yml) of the `.github` repo, called by each repo's own).

## How changes are made
- **Decide first:** a behaviour or look change starts as a small decision in the shell repo's [`docs/decisions/`](https://github.com/spectra-org/shell/blob/master/docs/decisions/README.md) (`NNN-name.md`; template and index in its `README.md`), with its **Flaws** and **Open** points. Visual changes come with a mockup ([`docs/designs/`](https://github.com/spectra-org/shell/blob/master/docs/designs/README.md)) and a gallery page ([`tools/gallery/`](https://github.com/spectra-org/shell/tree/master/tools/gallery)).
- Every unit (feature crate, app, kit crate) has a `README.md` ("How it works now") and an `AGENTS.md` (rules, gotchas, live-test checklist): read the unit's before changing it.
- Tests first for Rust. A config type change: run [`tools/nix-options/gen`](https://github.com/spectra-org/shell/blob/master/tools/nix-options/gen) in the shell repo (it writes every app's generated options).
- Live checks never touch your real session: use the repo's sandbox script (see its `AGENTS.md`, Safety rules).

## Commits and pull requests
- Commit messages are `unit: subject` (e.g. `music: resume at the saved position`), `unit!: subject` when it breaks config, protocol, CLI or the linked QML. Small commits.
- Before opening a pull request: `nix develop -c prek run --from-ref master --to-ref HEAD` and the tests.
- Coding agents: each repo's `AGENTS.md` is your brief.

By contributing you agree that your contribution is licensed under GPL-3.0-only, like the project.

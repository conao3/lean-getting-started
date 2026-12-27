# getting-started

Learning Lean 4 and developing editor tooling side by side works best when each topic lives in an isolated Lake package pinned to the same toolchain. `getting-started` collects small independent Lean 4 Lake projects locked to Lean 4.35.0 via a Nix flake, serving both as a hands-on introduction and as a testbed for [leaner-ts-mode](https://github.com/conao3/leaner-ts-mode.el).

## Quick start

Clone the repository, enter the Nix devShell (which provides Lean 4.35.0 and Lake), and check all projects:

```bash
git clone https://github.com/conao3/lean-getting-started.git
cd lean-getting-started
nix develop
make check
```

Run an individual project:

```bash
make -C src/01-basics run
make -C src/02-proofs run
```

You can also build and run directly through Nix, and enable the repository git hooks:

```bash
nix build
nix run
git config core.hooksPath .githooks
```

## Projects

Each directory under `src/` is an independent Lake project with its own `lakefile.toml`, `lean-toolchain`, and `lake-manifest.json`. The root `Makefile` discovers and builds every project automatically.

| Project | Topics |
| --- | --- |
| `src/01-basics` | Definitions, types, evaluation, and `IO` |
| `src/02-proofs` | Propositions, tactic proofs, and Unicode notation |

## Emacs setup

Enable `envrc-global-mode` so Emacs picks up the locked Nix flake toolchain, and install [leaner-ts-mode](https://github.com/conao3/leaner-ts-mode.el).

| Keybinding | Action |
| --- | --- |
| `C-c C-e` | Start Eglot in the current Lean buffer |
| `C-c C-g` | Open the Lean infoview |

## License

Licensed under the [Apache License 2.0](LICENSE). Maintained by `conao3`.

# Project: opencode-bwrap

`opencode-bwrap` is a single-file Bash launcher that runs OpenCode inside a Bubblewrap sandbox. It isolates OpenCode state, masks host identity/secrets, and mounts the current project at an opaque sandbox path.

Tech stack: Bash + `bubblewrap` (`bwrap`); no package manager, build system, or test framework is present.

## Workspace Overview

* `ocbw` - executable wrapper; all runtime setup, safety checks, bind mounts, environment shaping, and final `bwrap` execution live here.
* `.ocbw/` - local per-project sandbox runtime/cache/state created by the wrapper. Never commit it.

## Where To Look

* Path validation and protected host roots: `ocbw` near `WORKDIR`, `OCBW_PERSIST_ROOT`, `OCBW_CONFIG_ROOT`, and `PROTECTED_HOST_PATHS`.
* Safe directory creation: `init_root_dir` and `safe_mkdir_under`.
* Synthetic `/etc`: `build_synthetic_etc`; this intentionally avoids binding host `/etc`.
* Sandbox policy: `args=(...)`, denied binaries, fake `uname`, environment passthrough, and final `cmd` selection.

## Architectural Invariants

* Keep this as a host-side launcher: host filesystem checks and directory creation must happen before `exec bwrap`; sandbox behavior belongs in the `args` contract.
* Do not expose real host identity or secrets by default. Environment is cleared, `$HOME` becomes `/home/dev`, host `/etc` is replaced, and secret/env passthrough must remain explicit via `OCBW_PASS_ENV`.
* Do not bind protected host roots into the project sandbox. The wrapper refuses unsafe workdirs, protected state/config roots, and secret/tooling directories inside the project tree.
* Global OpenCode state is split intentionally: persistent share under `$OCBW_PERSIST_ROOT/home/.local/share/opencode`, global config under `$OCBW_CONFIG_ROOT`, and project-local state/cache under `.ocbw/`.
* The project is mounted read-write at `/workspace-<hash>` rather than its real host path. Preserve this opacity when adding paths or docs.
* Avoid adding fallback host mounts. Prefer synthetic, minimal files/directories over exposing broad host state.

## Development Practices

* Syntax check: `bash -n ocbw`
* Smoke test when `bwrap` and real `opencode` are available: `./ocbw --shell true`
* Inspect git state before committing: `git status --short`
* Commit only source/docs; never stage `.ocbw/`.

## Change Safety

* When changing path policy, test both accepted project paths and refused protected paths.
* When changing environment handling, verify no new host identity, credentials, or broad config directories become visible by default.
* When changing `bwrap` arguments, reason about mount order: later binds can mask earlier paths, and denied binaries rely on overlaying stubs over existing host binaries.

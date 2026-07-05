# opencode-bwrap

`opencode-bwrap` is a small Bash launcher that runs OpenCode inside a Bubblewrap sandbox. It keeps OpenCode usable for the current project while hiding host identity, secrets, and broad home-directory state by default.

## Requirements

- Linux with `bubblewrap` (`bwrap`)
- OpenCode on `PATH`, or `OCBW_OPENCODE=/path/to/opencode`
- Standard Unix tools used by the wrapper: `realpath`, `readlink`, `find`, `awk`

## Usage

```sh
./ocbw [opencode args...]
./ocbw --shell [command...]
```

The current project is mounted read-write at an opaque sandbox path like `/workspace-<hash>`. Sandbox state and caches are stored under project-local `.ocbw/`; do not commit that directory.

## Configuration

- `OCBW_PASS_ENV=NAME,OTHER_NAME` explicitly passes selected environment variables, such as API keys, into the sandbox.
- `OCBW_PERSIST_ROOT` changes the global persistent OpenCode state root.
- `OCBW_CONFIG_ROOT` changes the global OpenCode config root.
- `OCBW_OPENCODE_CONFIG_CONTENT` overrides the inline OpenCode config JSON.

By default, the wrapper clears the environment, uses `/home/dev` as `HOME`, builds a synthetic `/etc`, masks host identity, and denies common host-mutation or discovery tools inside the sandbox.

## Checks

```sh
bash -n ocbw
./ocbw --shell true
```

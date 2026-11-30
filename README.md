# sbx-kits

[![CI](https://github.com/jamessawle/sbx-kits/actions/workflows/pr-check.yml/badge.svg?branch=main)](https://github.com/jamessawle/sbx-kits/actions/workflows/pr-check.yml?query=branch%3Amain)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/jamessawle/sbx-kits/badge)](https://scorecard.dev/viewer/?uri=github.com/jamessawle/sbx-kits)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/13983/badge)](https://www.bestpractices.dev/en/projects/13983/passing)
[![Latest release](https://img.shields.io/github/v/release/jamessawle/sbx-kits?sort=date&label=release)](https://github.com/jamessawle/sbx-kits/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Reusable [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) (`sbx`) kits
for running coding agents in isolated environments. Each kit grants one focused
capability so projects can compose only the policy they need.

Tested with `sbx 0.54.1`.

> [!IMPORTANT]
> A kit can install software as root and expand a sandbox's network access. Pin
> trusted sources to an immutable release tag or commit, and review each kit's
> security implications before applying it.

## Getting started

### 1. Check the prerequisites

Install Docker Sandbox using the upstream
[platform instructions](https://docs.docker.com/ai/sandboxes/get-started/), sign
in, and confirm that the supported CLI is available:

```sh
sbx login
sbx version
```

You also need a local project directory and credentials for the coding agent you
intend to run. This repository currently tests `sbx 0.54.1`; other releases may
interpret the experimental kit format differently.

Every kit here uses kit format v3. Docker Sandbox refuses to mix v3 kits with
v1 or v2 kits in one sandbox, and its built-in agents are v3 kits, so compose
these kits only with other v3 kits. Releases up to `v2026.10.01` contain v2
kits that need an older `sbx`.

### 2. Select and compose kits

Start with the capability you need, then add its stated dependencies:

- Use a kit from `kits/language` to isolate generated project state from the
  bind-mounted host workspace. It does not install a toolchain.
- Use a `network-*` kit from `kits/mise` with Docker's v3 Mise kit,
  [`docker.io/sbx/mise`](https://hub.docker.com/r/sbx/mise), when Mise must
  download that toolchain.
- Add `harness-codex` only when you want the repository's pinned Codex version
  instead of the version bundled with Docker Sandbox.

The [kit catalogue](#kit-catalogue) links to the capabilities, required
composition, visible behavior, security implications, and constraints of every
kit.

### 3. Pin every remote kit

A Git kit reference has two selectors:

```text
git+https://github.com/jamessawle/sbx-kits.git#ref=vYYYY.MM.NN&dir=kits/harness/harness-codex
```

- `ref` selects a tag, branch, or commit. Prefer a release tag or commit rather
  than a moving branch.
- `dir` selects one kit directory within the repository.

Releases use CalVer tags in the form `vYYYY.MM.NN`, where `NN` is the release
sequence within the month. A release is created whenever a change under `kits/`
reaches `main`; months without kit changes have no release. Tags are immutable
snapshots of every kit in the repository. Check the latest-release badge before
copying an example if you want a newer snapshot.

### 4. Allow the publishers and create the sandbox

Remote Git kits are rejected unless their publishers are in Docker Sandbox's
allowed-sources policy. The setting replaces the whole list, so retain Docker
Hub and allow this repository:

```sh
sbx settings set kit.allowedSources \
  '["docker.io/","github.com/jamessawle/"]'
```

From the Node.js project you want to mount, create a named Codex sandbox with a
pinned kit set and isolated `node_modules`. Set `release` to the latest release
tag:

```sh
release=vYYYY.MM.NN
kits=git+https://github.com/jamessawle/sbx-kits.git
sbx create --name my-project \
  --kit docker.io/sbx/mise:2026.11.15-0 \
  --kit "$kits#ref=$release&dir=kits/harness/harness-codex" \
  --kit "$kits#ref=$release&dir=kits/language/node-npm" \
  --kit "$kits#ref=$release&dir=kits/mise/network-node" \
  codex .
```

`--kit` can be repeated: Docker Sandbox composes the mixins with the selected
agent. The final `.` bind-mounts the current project as its workspace. Quote Git
references because `&` has special meaning in shells. Docker Sandbox builds each
Git or local v3 kit with BuildKit when it creates the sandbox; published OCI
kits such as `docker.io/sbx/mise` are pulled instead.

Inspect the resulting kit set, then attach to the agent:

```sh
sbx inspect my-project
sbx run --name my-project
```

## Kit catalogue

### Harness

Harness kits install or override coding-agent CLIs independently of the Docker
Sandbox release.

| Kit                                  | Directory                    | Purpose                                                              |
| ------------------------------------ | ---------------------------- | -------------------------------------------------------------------- |
| [Codex](kits/harness/harness-codex/) | `kits/harness/harness-codex` | Pins Codex independently of the version bundled with Docker Sandbox. |

### Language

Language kits isolate platform-specific project state from the bind-mounted
host workspace. They can be used independently when their toolchain is already
available.

| Kit                                     | Directory                 | Purpose                                                          |
| --------------------------------------- | ------------------------- | ---------------------------------------------------------------- |
| [Node & npm](kits/language/node-npm/)   | `kits/language/node-npm`  | Isolates Linux `node_modules` and permits npm package downloads. |
| [Python & uv](kits/language/python-uv/) | `kits/language/python-uv` | Isolates Python generated state and permits package downloads.   |

### Mise network

Mise network kits grant the additional hosts required to resolve and install a
specific toolchain. Each declares `requires: ["mise"]`, so compose it with
[`docker.io/sbx/mise`](https://hub.docker.com/r/sbx/mise).

| Kit                                                 | Directory                     | Purpose                                                       |
| --------------------------------------------------- | ----------------------------- | ------------------------------------------------------------- |
| [Go Network](kits/mise/network-go/)                 | `kits/mise/network-go`        | Permits Go toolchain, module, and checksum downloads.         |
| [Hugo Network](kits/mise/network-hugo/)             | `kits/mise/network-hugo`      | Permits Hugo Extended version resolution.                     |
| [Node.js Network](kits/mise/network-node/)          | `kits/mise/network-node`      | Permits Node.js toolchain and npm package downloads.          |
| [Python & uv Network](kits/mise/network-python-uv/) | `kits/mise/network-python-uv` | Permits Python, uv, Pyright toolchain, and package downloads. |
| [Zig Network](kits/mise/network-zig/)               | `kits/mise/network-zig`       | Permits Zig toolchain downloads.                              |

## Kit descriptor reference

Each catalogue directory is a kit format v3 mixin. Its canonical definition is
the directory's `kit.yaml`, such as `kits/language/node-npm/kit.yaml`. Docker
Sandbox accepts any descriptor filename as long as the directory holds exactly
one, and names the kit after the directory, so `kits/mise/network-go` is the
kit `network-go`. The [upstream authoring guide](https://docs.docker.com/ai/sandboxes/customize/author/)
and [v3 specification](https://github.com/docker/sandbox-kit-spec/blob/main/docs/spec/SPEC-v3.md)
document the complete experimental format; this section explains the fields
used in this repository and what users will observe.

### Identity

```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
kind: mixin
displayName: Node.js npm workspace isolation
description: Keeps Linux node_modules out of bind-mounted host workspaces
```

- The first line selects Docker's kit build frontend. Without it, Docker Sandbox
  tries to build the descriptor as a Dockerfile and fails.
- `schemaVersion: "3"` selects the format understood by `sbx 0.54.1`.
- `kind: mixin` means the kit extends the agent workload chosen by `sbx create`;
  it does not define a complete sandbox or agent by itself.
- A v3 descriptor has no `name` field. Directory names are therefore unique
  across this catalogue.
- `displayName` and `description` are human-readable metadata.

### Requirements

```yaml
requires: ["mise"]
```

`requires` lists names that another kit in the same sandbox must `provide`.
`docker.io/sbx/mise` provides `mise`, so the Mise network kits fail to compose
without it.

### Network capabilities

```yaml
capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      install:
        allow:
          - github.com
      runtime:
        allow:
          - registry.npmjs.org
```

`runtime.allow` adds outbound destinations for the running agent. `install.allow`
is open only while install hooks run and is closed before the agent starts. An
entry permits access; it does not install or configure the named tool. These
rules broaden the sandbox's security boundary and can still be overridden by a
more restrictive organization policy. Review the exact hosts in the selected
kit's descriptor.

### Environment variables

```yaml
args:
  uvProjectEnvironment:
    default: /home/agent/.cache/python-uv/venv
    env: UV_PROJECT_ENVIRONMENT
```

A v3 mixin has no environment field. An argument with `env` exports its value
to agent processes, and `default` supplies the value when the user passes no
`--kit-arg`. Values are visible inside the sandbox. Never store credentials
here, and do not override `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`, or their
lowercase forms; Docker Sandbox manages those variables to enforce network
policy.

### Lifecycle commands and files

```yaml
capabilities:
  - type: com.docker.sandbox/lifecycle@1
    config:
      install:
        - command: curl --fail --output /tmp/example https://example.com/tool
          user: "0"
          description: Install a pinned tool
      files:
        - path: /home/agent/.cache/example/.keep
          mode: "0644"
          content: ""
      startup:
        - command: [bash, -c, 'example-daemon --root "$WORKSPACE_DIR"']
          user: "0"
          env: [WORKSPACE_DIR]
          description: Start the service
```

- `install` runs once during sandbox creation. A string command is run through
  a shell, and install hooks default to root.
- `files` writes the declared path and content before the agent starts. The
  file belongs to the agent user; `mode` is an octal permission string.
- `startup` runs on every sandbox start. A list `command` is executed directly
  rather than interpreted by a shell; use an explicit shell entry
  (`[bash, -c, "..."]`) when shell syntax is required. Startup commands must be
  idempotent.
- `user` selects the numeric user. `"0"` is root. `env` names the variables a
  hook may read, such as `WORKSPACE_DIR`. `description` explains the operation
  shown to users and maintainers.

Install and startup behavior is privileged. Inspect commands before trusting a
kit. Startup hooks may still be running when `sbx create`, `sbx run`, or the
first `sbx exec` makes the agent available; a dependent operation must perform
its own readiness check.

## Troubleshooting

### The kit source is not allowed

If creation reports that a source is not in the allowlist, inspect the current
setting and add the narrow publisher prefixes you trust:

```sh
sbx settings get kit.allowedSources
sbx settings set kit.allowedSources \
  '["docker.io/","github.com/jamessawle/"]'
```

For a one-command override, set
`DOCKER_SANDBOXES_KIT_ALLOWED_SOURCES` to the same JSON array.

### Creation reports mixed kit formats

`cannot mix v3 kits with v1/v2 kits in one sandbox` means at least one `--kit`
is still a v1 or v2 kit. Use a release of this repository newer than
`v2026.10.01`, and replace v2 community kits with their published v3 form, for
example `docker.io/sbx/mise`. Do not use `"*"`
unless you intentionally trust every remote kit source.

### A changed kit has no effect

`--kit` is applied when a sandbox is created. A new ref does not mutate an
existing named sandbox. Use `sbx kit add <sandbox> <kit-reference>` to augment a
running sandbox, or remove and recreate the sandbox when you need to replace or
remove a kit. Pinning a moving branch also leaves existing sandbox state
unchanged.

### A command races the Node.js mount

Docker Sandbox does not wait for startup hooks before making the agent or
`sbx exec` available. With `node-npm`, wait until
`$WORKSPACE_DIR/node_modules` is a mount point before installing dependencies.
The [kit reference](kits/language/node-npm/#operational-constraints) includes a
ready-to-use polling command.

### Python or uv writes to an unexpected location

`python-uv` intentionally sets `UV_PROJECT_ENVIRONMENT` and
`PYTHONPYCACHEPREFIX` to sandbox-local paths. Inspect them inside the sandbox:

```sh
sbx exec my-project sh -c \
  'printf "%s\n%s\n" "$UV_PROJECT_ENVIRONMENT" "$PYTHONPYCACHEPREFIX"'
```

Project-level configuration that overrides either variable also overrides the
kit's isolation behavior.

### Mise cannot resolve or install a toolchain

A Mise network kit grants network access only. Also compose
`docker.io/sbx/mise`, declare the tool version in the project, and select the
matching network kit. If resolution still fails, compare the failing hostname
with the kit's `network-policy@1` allow list and inspect the effective policy
with `sbx policy ls`.

### General startup or configuration failure

Run `sbx diagnose`, inspect the sandbox and effective network policy, then retry
the failing command explicitly:

```sh
sbx diagnose
sbx inspect my-project
sbx policy ls
sbx exec -it my-project bash
```

When reporting a reproducible problem, include the `sbx` version, pinned kit
references, relevant diagnostic output, and the kit's documented constraints.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the development environment,
validation commands, and release checks.

## License

[MIT](LICENSE)

# harness-codex

Pins Codex independently of the version bundled with Docker Sandbox.

Specification: [`harness-codex.yaml`](harness-codex.yaml)

## Capabilities

- Installs the exact Codex CLI version pinned in the specification.
- Allows release downloads from GitHub while the install hook runs.
- Allows Codex model traffic to `chatgpt.com:443`.

## Composition

Apply this mixin when a sandbox needs the pinned Codex version rather than the
version bundled with its `sbx` release. It is unnecessary when the bundled
version is acceptable. It can be composed with any language or toolchain kit
required by the project.

## Externally visible behavior

During sandbox creation, the install hook runs as root. It downloads Codex's
native package for the sandbox architecture from the GitHub release
`rust-v<version>`, verifies it against the release's `codex-package_SHA256SUMS`,
and extracts it under `/home/agent/.codex/packages/standalone/releases/`. It
then points `/home/agent/.codex/packages/standalone/current` and
`/home/agent/.local/bin/codex` at that release, which is how the
`docker.io/sbx/codex` workload resolves `codex`. The installed version is the
`@openai/codex` package version shown in the specification.

## Security implications

The install hook downloads and extracts an executable as root. GitHub hosts are
open only during the install phase; the runtime network policy adds only the
Codex service on HTTPS port 443. The checksum file comes from the same release
as the package, so it detects corruption rather than a compromised release.
Review the pinned version before applying the kit; authentication values are
not declared by this kit.

## Operational constraints

Docker Sandbox normally couples its `sbx` and Codex versions. This kit creates a
second compatibility pin. Test each Codex upgrade against the supported `sbx`
release, then publish the change under a new repository tag. The install hook
runs only when the kit is applied during sandbox creation. On workloads other
than `docker.io/sbx/codex`, `codex` resolves to the pinned release only if
`/home/agent/.local/bin` is on `PATH`.

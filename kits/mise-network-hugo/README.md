# mise-network-hugo

Permits Hugo Extended version resolution.

Specification: [`mise-network-hugo.yaml`](mise-network-hugo.yaml)

## Capabilities

- Allows version resolution through `mise-versions.jdx.dev`.

## Composition

The kit declares `requires: ["mise"]`, so Docker Sandbox refuses to compose it
unless another kit in the sandbox provides `mise`.

Compose this mixin with Docker's v3 Mise kit,
[`docker.io/sbx/mise`](https://hub.docker.com/r/sbx/mise), which
supplies the GitHub release hosts used for the Hugo download, and a project that
declares its Hugo version.

## Externally visible behavior

`mise-versions.jdx.dev` is added to the sandbox's outbound network policy. The
kit runs no commands, writes no files, and sets no environment variables.

## Security implications

The kit expands outbound access to the version-resolution service. The
`docker.io/sbx/mise` kit separately controls access to the executable download
source. Review both kits before composition; organization policy may still deny
a host.

## Operational constraints

This kit does not install Hugo or configure a project toolchain version. It is
insufficient without the `docker.io/sbx/mise` kit because the actual Hugo Extended
artifact is hosted on GitHub.

# mise-network-zig

Permits Zig toolchain downloads.

Specification: [`mise-network-zig.yaml`](mise-network-zig.yaml)

## Capabilities

- Allows Zig toolchain downloads from `ziglang.org`.

## Composition

The kit declares `requires: ["mise"]`, so Docker Sandbox refuses to compose it
unless another kit in the sandbox provides `mise`.

Compose this mixin with Docker's v3 Mise kit,
[`docker.io/sbx/mise`](https://hub.docker.com/r/sbx/mise), and a
project that declares its Zig version.

## Externally visible behavior

`ziglang.org` is added to the sandbox's outbound network policy. The kit runs
no commands, writes no files, and sets no environment variables.

## Security implications

The sandbox can download executable Zig toolchains from `ziglang.org`. Review
the selected version before execution; organization policy may still deny the
host.

## Operational constraints

This kit grants network access only. It does not install Zig or configure a
project toolchain version.

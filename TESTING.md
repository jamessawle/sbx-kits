# Testing strategy

The standard test command runs the complete deterministic suite and enforces
coverage for every production JavaScript module:

```sh
mise run test
```

`mise run validate` additionally runs formatting, static analysis, metadata
validation, and `sbx kit validate` for every public kit. Pull requests and
pushes to `main` run that complete validation in GitHub Actions.

`sbx kit validate` needs a signed-in Docker session for v3 source kits, and
`--offline` refuses them. CI therefore sets `KIT_VALIDATOR=buildx`, which builds
each descriptor with `docker buildx build` through Docker's v3 kit frontend,
the same build `sbx` runs and the step that strictly validates the descriptor.
Run `mise run validate` with a signed-in `sbx` before a release to cover the
checks that only `sbx` performs.

## Automated test inventory

| Area                     | Level                | Evidence                                                                                                                                                                                                                                                                  |
| ------------------------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kit metadata validator   | Unit                 | Temporary repository fixtures exercise valid metadata and structural failures.                                                                                                                                                                                            |
| Dependency updater       | Unit and integration | Injected npm and filesystem boundaries cover current, updated, malformed, missing, duplicate, registry-failure, and write-failure behavior. A CLI test uses a local fake `npm`; it never contacts the public registry.                                                    |
| Sandbox orchestration    | Integration          | The actual Bash entry point runs against a recording `sbx` replacement and exercises validation, attach, rebuild, absent/existing sandboxes, missing CLI, and invalid actions.                                                                                            |
| Git hooks                | Integration          | The actual hook entry points and Mise task scripts run with recording process boundaries, including missing dependencies, ordinary pushes, and tag validation.                                                                                                            |
| Node workspace isolation | Runtime smoke test   | The startup command embedded in `kits/language/node-npm/kit.yaml` runs with controlled mount commands and exercises first-run, already-mounted, and missing-workspace behavior. Its install command runs against a recording `apt-get`, with and without `mount` present. |
| Codex version override   | Runtime smoke test   | The install command embedded in `kits/harness/harness-codex/kit.yaml` runs against fixture release assets and exercises checksum verification and the standalone package links.                                                                                           |
| All kit specifications   | Tool integration     | `mise run validate` invokes the pinned Docker Sandbox CLI's `sbx kit validate` for each public kit, which builds it with Docker's v3 kit frontend.                                                                                                                        |

## Coverage policy

Node's test runner instruments both production JavaScript locations:

- `scripts/**/*.mjs`
- `.github/scripts/**/*.mjs`

The aggregate branch threshold is 80%. The threshold is part of `npm test`, so
the same command enforces it locally, in required pull-request CI, on `main`,
and before a release tag is pushed.

V8 line and branch instrumentation cannot meaningfully measure Bash scripts or
declarative YAML kit specifications. They are intentionally excluded from the
JavaScript percentage. Their behavior is instead checked by assertion-rich
process tests, runtime command smoke tests, ShellCheck, and `sbx kit validate`.

## Docker-backed boundary

CI installs the pinned Docker Sandbox CLI and builds every kit, but it does
not create a live agent sandbox. Live creation requires an authenticated Docker
backend, agent credentials, network access, privileged bind mounts, and external
registries; treating those dependencies as a required test would make failures
non-deterministic.

Maintainers can exercise that end-to-end boundary before a release with:

```sh
mise run sandbox rebuild
```

The deterministic runtime smoke tests cover the executable Node isolation and
Codex version override kits. The Python isolation and Mise network kits are
declarative:
their observable behavior is environment or network policy, so metadata and
Docker Sandbox validation are the reliable automated checks.

## OpenSSF evidence

The project requires tests for major new and changed executable functionality
in its [contribution policy](CONTRIBUTING.md#testing-policy), with explicit
exception and alternative-validation requirements. Recent auditable examples
show the policy already in practice:

- The [kit metadata validator change][metadata-change] added the executable
  validator and [focused fixture tests][metadata-tests] in the same commit.
- The [expanded automation coverage change][coverage-change] refactored the
  dependency updater for testable boundaries and added focused updater, shell,
  and runtime test suites alongside the production changes.

[metadata-change]: https://github.com/jamessawle/sbx-kits/commit/1516f61341ceee27822497ec27fa4311e3cef13e
[metadata-tests]: https://github.com/jamessawle/sbx-kits/blob/1516f61341ceee27822497ec27fa4311e3cef13e/test/validate-kit-metadata.test.mjs
[coverage-change]: https://github.com/jamessawle/sbx-kits/commit/919aa7a7705d329b4563753a7d8c2cf66de838cb

- `dynamic_analysis` is supported by measured branch coverage above 80% for all
  instrumentable production JavaScript, plus automated dynamic shell and kit
  command tests.
- `dynamic_analysis_enable_assertions` is supported by explicit Node assertions
  across success and failure paths; assertions are not disabled in test builds.
- `test_most` is not claimed project-wide. The suite covers the repository's
  principal executable automation, but live Docker-backed behavior and every
  possible declarative network-policy outcome are not automated.

This distinction keeps the assessment tied to repeatable evidence without
treating declarative validation as line or branch coverage.

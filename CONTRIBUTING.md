# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's docs.
2. Run standalone `go test ./...` or a focused affected-package test.
3. Identify direct consumers of any changed public contract.
4. Preserve unrelated work and generated/corpus provenance.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update the affected
stable entries in the [specification decision register](docs/specification-decisions.md),
and complete the Specification Decisions section of the pull request template.
An unresolved interpretation or stale source pin is release-blocking; peer
behavior cannot silently select policy.

Mutation testing is optional and developer-local, not a PR prerequisite.

Do not add package-local workflows, permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

Use Go 1.27.2 for development and CI; the module minimum remains Go 1.27.0.
Standalone `go test ./...` runs deterministic tests, fuzz seeds and saved corpus
regressions without sibling checkouts or ecosystem ledgers. It does not actively
explore new fuzz inputs. External Test262 tests skip without `TEST262_ROOT`;
JavaScript differential tests use available engines and skip without enough
peers. Hosted replacement diagnostics are separate selected assertions, not
proof supplied by an ordinary local test run.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base.

CI also repeats the leak assertion ten times, and runs
`scripts/check-safety.sh`, `scripts/check-docs.sh`, the pinned Test262 corpus
with provenance (`scripts/run-test262.sh all`), the Node.js and Bun
differential (`scripts/run-differential.sh`, which downloads checksum-pinned
peers) and a short fuzz smoke for each of the four native fuzz targets. For
longer local exploration, select one target:

```bash
GOMAXPROCS=2 go test -run '^$' -fuzz '^FuzzCompileAndMatch$' -fuzztime=2s -parallel=1 -timeout=2m .
```

Parser, matching, replacement, cancellation and limit changes retain their
affected fixtures and conformance; public API changes retain compatibility and
direct-consumer checks. Report unavailable, skipped and failed checks honestly;
local tests are not external-corpus or hosted diagnostic qualification.

glippy accepts the existing findings recorded in `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.

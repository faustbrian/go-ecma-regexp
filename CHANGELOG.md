# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses semantic versioning.

## 2.0.2 - 2026-10-22

### Changed

- Publish the current source and documentation with a fresh immutable tag.
- Build with Go 1.27.3 to address GO-2026-6809 in `crypto/x509`.
  Consumers should use Go 1.27.3 or newer.

## [Unreleased]

### Changed

- Run CI with this repository's own `scripts/check.sh` and standard tools
  pinned in `tools/go.mod`: `go vet`, race-enabled tests, glippy, govulncheck,
  gosec, gitleaks and apidiff, plus the existing safety, documentation,
  Test262 and differential scripts. The repository no longer depends on
  go-library-tools; `.golib.yaml`, `modules.json`, `packages.json`, the
  Makefiles, the cspell setup, the API text baseline and the `.verification`
  evidence are removed.
- List every token kind, class operation and class builtin explicitly in the
  parser, compiler and matcher switches for the Golib lint floor. Parsing
  and matching results are unchanged.

## [2.0.1] - 2026-10-13

### Fixed

- Return a typed syntax error for negative search starts in Unicode mode,
  including collection, replacement and JSON Schema pattern entrypoints.
- Collapse mandatory repetitions of zero-bytecode bodies instead of expanding
  large finite counts, preserving captures, assertions and instruction limits.
  [9b190c1eff](https://github.com/faustbrian/go-ecma-regexp/commit/9b190c1effc11eeaf3649f14488c3ae8c33b6648)

### Changed

- Clarify parser/VM budgets, UTF-16 capture and index ownership, stateless versus
  Session progression, and existing negative-start and AST metadata limitations.
  Distinguish cooperative logical accounting from hard memory/time guarantees
  without changing runtime algorithms or specification inputs.
  [a6e73b091d](https://github.com/faustbrian/go-ecma-regexp/commit/a6e73b091d6f09b0024ae289c14c49928ec99542)
- Publish v2 security guidance and connect package adoption navigation.
  [73cf8a8659](https://github.com/faustbrian/go-ecma-regexp/commit/73cf8a86593f6540c650cc431c6f8659f45fbcd2),
  [e02aa34a3e](https://github.com/faustbrian/go-ecma-regexp/commit/e02aa34a3eea66c73f298e770bd3b15cd6ee2321)
- Keep contributor checks bounded, standardize the risk-based policy and
  enforce source-documentation contracts while retaining release gates.
  [a1c8492c25](https://github.com/faustbrian/go-ecma-regexp/commit/a1c8492c258a62b7dcea1266d6e8f40339f6f240),
  [1b9aeca696](https://github.com/faustbrian/go-ecma-regexp/commit/1b9aeca6965447b645569091ab67d888fe351b14),
  [65b9f86c7e](https://github.com/faustbrian/go-ecma-regexp/commit/65b9f86c7ed6c015494401611f773c78caa7aeff)
- Adopt authenticated shared supply-chain tooling and monitor npm
  dependency updates without changing Go runtime dependency locks.
  [d070f36912](https://github.com/faustbrian/go-ecma-regexp/commit/d070f369126227dcb8470962beaf2de28e153d4b),
  [136a851837](https://github.com/faustbrian/go-ecma-regexp/commit/136a851837f99404bcc6614cd559dbbd0fd779e8)
- Use explicit background contexts in audit regressions without changing
  cancellation or runtime behavior.
  [e5c4b0c5fd](https://github.com/faustbrian/go-ecma-regexp/commit/e5c4b0c5fdace1b3e7c146b11ef5ee164a0311c9)

## [2.0.0] - 2026-10-08

Publish the Go 1.27 `/v2` major with independently bounded replacement
admission, charged consumed-name work, Unicode capture-name identity, and
cooperative preparation cancellation. Update imports and review the
[migration guide](docs/migration.md); the original v1 module has no backport
of the replacement admission repair.

The preparation entries below record work before publication; their
preparation wording is historical.

### Fixed

- Resolve Unicode named replacements using the capture-name identity from
  the parser instead of truncating UTF-16 code units. Distinct and absent
  names no longer alias ASCII captures; replacement work remains bounded.

### Security

- Apply input byte and code-point allowances independently to replacement
  templates before substitution, and charge consumed token/name work to the
  shared step budget. Previously accepted templates may now be refused;
  this compatibility change requires a major release, not a v1 patch.
- Honor caller cancellation before input admission and during bounded UTF-8
  and UTF-16 preparation. Preserve session state when cancellation is
  observed, including out-of-range execution starts.

### Changed

- Prepare the v2 root module and `/v2` imports on main for the narrowed
  replacement resource policy. V2 publication remains pending; source stays
  in the same repository root and requires Go 1.27.
- Refresh the reviewed ECMA publication-index monitor while retaining the
  ECMAScript 2025 source and Unicode 16 semantic contracts. The supported
  specification and generated inputs are unchanged.

## [1.1.1] - 2026-10-06

### Changed

- Update the private documentation parser to smol-toml v1.9.0 to remove
  quadratic TOML key parsing; the Go module dependency graph is unchanged.
- Refresh the immutable shared workflow and current ECMA publication-index
  observation while retaining ECMAScript 2025, Unicode 16, the public API,
  and the supported Go toolchain. Normative inputs remain unchanged.

## [1.1.0] - 2026-10-01

### Changed

- Require Go 1.27.0 instead of Go 1.26.6. Upgrade consumer toolchains
  before adopting v1.1.0; the exported API, ECMAScript 2025 behavior, and
  generated Unicode 16 data remain unchanged.
- Require V8 and JavaScriptCore in the owned interoperability operation,
  with checksum-pinned Node 24.4.1 and Bun 1.3.14 and the maintained Go
  peers. Node and Deno alone no longer satisfy the release-family gate.
- Review the monitored ECMA 17th-edition publication page and Unicode
  18.0 release notice while explicitly retaining ECMAScript 2025 and
  Unicode 16 semantic pins; refresh only their release-index monitors.

- Keep reusable CI and its checked-out tooling on the same v1.8.4 source
  while retaining the checksum-verified v1.4.0 CLI bootstrap.

- Adopt the checksum-verified `go-library-tools` v1.3.0 CLI, publish complete
  schema-v2 cohesion metadata, and expose the repository-local
  `make cohesion` validation target.

- Pin reusable CI to the v1.3.0 workflow so the required repository contract
  enforces cohesion metadata alongside the existing specification gates.

- Advance to the checksum-verified `go-library-tools` v1.4.0 CLI and enforce
  online specification monitoring from local `make ci` while retaining
  package-owned source and evidence.

- Pin reusable CI to the immutable v1.4.0 W14 workflow while retaining the
  existing cohesion and specification gates.

- Adopt the pinned `go-library-tools` v1.2.0 CLI and reusable workflow so CI
  enforces specification decisions, conformance bindings, source monitoring,
  and change control while retaining package-owned policy and verification
  evidence.

### Documentation

- Refresh the monitored ECMA release-page digest after confirming the latest
  presentation change retains the reviewed 17th-edition publication boundary
  and does not change the pinned 16th-edition language contract.

- Add the public package map, executable quick start, actionable
  troubleshooting, and direct support and security navigation, and require
  those entry points in the documentation gate and catalog.

- Add the canonical module installation command and consolidate README
  navigation under one documentation entry point.

- Record the current presentation-only ECMA release-page refresh while
  retaining the reviewed 17th-edition publication boundary and pinned
  16th-edition language contract.

- Record the behavior-neutral review of the ECMA-262 17th edition publication
  while retaining the pinned 16th-edition language and RegExp contracts, and
  refresh the monitored release-page digest.

- Record a follow-up review of the ECMA release page and update its monitored
  digest without changing the pinned language contract.

- Link the public module to the immutable v1.3.0 ecosystem index and correct
  the README's stale pre-release status for the existing v1.0.0 release.

- Advance the public module link to the immutable v1.4.0 ecosystem index.

- Declare the complete ECMA-262, Test262, Unicode, and JSON Schema
  interpretation surface in the
  [specification decision register](docs/specification-decisions.md), with
  strict machine records, conformance bindings, source monitoring,
  maintained-peer differential evidence, and append-only content history:
  - ECMAREGEXP-DEC-001 sha256:06fc6bec563a10c4bb86eaa1d9567f027b5ee86b074e05d69d492b0142557a4c
  - ECMAREGEXP-DEC-002 sha256:d7ba3054e0cf4a0c1ddefbe02c0edc6ed56e384724e25790acb8521c5751e954
  - ECMAREGEXP-DEC-003 sha256:15e79d2f5cac76a854210f68a2fd62cb09b788c91fef58e00035c272f8c2c7a6
  - ECMAREGEXP-DEC-004 sha256:129018c819bbd1cc16ce293427f198b1bca66126696509d9dad5be34e4f44ef0
  - ECMAREGEXP-DEC-005 sha256:1aeffca94e50698c7e2d7139ed7913565eb4643a172127a89582018c1eba4582
  - ECMAREGEXP-DEC-006 sha256:76a3c8601c5ae3a452faa67b4cd8d7dd5f35a4b85afa009f4ad20dd4714831e4
  - ECMAREGEXP-DEC-007 sha256:a8826a4999bf642e94eedad24d4e09c261507d421e6fa272316535045ea6a4e9
  - ECMAREGEXP-DEC-008 sha256:adc13a31805699778029f0fd0bf75c3b8469232f34616a518d9248928e902ecf
  - ECMAREGEXP-DEC-009 sha256:5d0a91fb12b8bee52c980a9af4fb34378546d795a9ea19b0ce0256d9bf89289c
  - ECMAREGEXP-DEC-010 sha256:904a373c1a9eaf0c9377af0d017158712b218c81ba81a56a0782d5f7a845424d
  - ECMAREGEXP-DEC-011 sha256:f32b68e9205973d69582df04974e363e8707b3221cea4fcabee34182a2615304
  - ECMAREGEXP-DEC-012 sha256:0333f7e28955d7a4adef530bdf23a56c416dc035fe462b3065e8fe9aa2ac194d
  - ECMAREGEXP-DEC-013 sha256:b1bd205e6b1f22094011061bf515005e428c145a87209eceebb8308080aafd37

- Replace the archived monorepo link with package-owned documentation.

## [1.0.0] - 2026-08-25

### Changed

- Exclude intentional nested modules from root local-proxy archives so local,
  bootstrap, CI, and public module checksums describe the same source
  boundary.

- Track the pinned documentation-tool lockfile so clean CI checkouts install
  the exact validated cspell dependency.

- Reconcile standalone dependency checksums against deterministic current
  module archives so CI, local verification, and release consumers resolve
  identical content.

- Harden standalone documentation validation with deterministic spelling and
  link checks, package-specific documentation gates, and repository-local
  contributor guidance.

### Documentation

- Link the package README to package-owned documentation.

### Fixed

- Express UTF-16 narrowing bounds directly so static analysis can verify that
  parsed code points and literal units cannot truncate.

### Changed

- Publish the module from its standalone `github.com/faustbrian/go-ecma-regexp` identity while preserving its documented API and behavior.
- Provision Test262 in a task-owned disposable directory for conformance and
  provenance gates instead of relying on shared `/tmp` state.
- Delegate local mutation checks to the canonical exact-100 repository runner
  instead of maintaining package-local exclusions and reduced thresholds.
- Mutation campaigns reuse the external Test262 coverage baseline while
  exercising each mutant without reinvoking the external corpus.
- Provision pinned Node and Deno runtimes for the required multi-engine
  differential test in repository CI.

### Distribution

- Include the canonical MIT licence in the independently published module.

### Compatibility

- Added a pinned module export baseline so incompatible public API changes
  fail the canonical repository gate.

### Added

- A canonical, evidence-linked specification decision register covering the
  supported edition, Pattern-only scope, text and index models, Unicode modes,
  JSON Schema behavior, bounded execution, Test262, and peer interoperability.
- Closed ECMAScript 2025 tokenizer, parser, immutable AST, compiler, and
  bounded matcher.
- Captures, backreferences, lookaround, scoped modifiers, Annex B grammar,
  Unicode 16.0.0 properties, and Unicode Sets.
- UTF-16-exact matching, search, replacement, split, and stateful execution.
- JSON Schema Draft 2020-12 pattern profile.
- Differential Node.js and Deno vectors plus fuzz surfaces.
- Complete applicable pinned Test262 accounting with delegated matcher runs
  and structural generated-data verification.
- A canonical interoperability target that provisions and verifies the pinned
  Test262 corpus before running conformance and differential checks.
- Separate official Test262 conformance from independent-engine differential
  interoperability so both results remain attributable.

### Security

- Parse decimal backreferences and hexadecimal escapes at their destination
  widths before conversion, and branch before converting UTF-16 code units.
- Finite parse, compile, execution, output, and wall-time budgets.
- Synchronous context cancellation without hidden worker goroutines.
- Meaningful 100% production statement coverage and exact 100% mutation
  efficacy for every viable mutant.

[Unreleased]: https://github.com/faustbrian/go-ecma-regexp/compare/v2.0.1...HEAD
[2.0.1]: https://github.com/faustbrian/go-ecma-regexp/compare/v2.0.0...v2.0.1
[1.1.0]: https://github.com/faustbrian/go-ecma-regexp/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/faustbrian/go-ecma-regexp/releases/tag/v1.0.0

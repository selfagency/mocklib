---
goal: "Integrated Technical Specification and Detailed Implementation Plan for mocklib"
version: "1.1"
date_created: "2026-04-26"
last_updated: "2026-04-26"
owner: "mocklib Team"
status: "Planned"
tags:
  - feature
  - architecture
  - migration
  - registry
  - cli
  - mcp
  - agent-skill
  - monorepo
  - typescript
  - javascript
---

# `mocklib` Integrated Technical Specification and Implementation Plan

![Status: Planned](https://img.shields.io/badge/status-Planned-blue)

## 1. Purpose

This document is the canonical implementation plan for `mocklib`.

It combines:

- the original implementation plan
- the technical specification
- the MCP server and LLM agent skill additions
- the `oxc` and `rumdl` tooling decisions
- the new ability to install TypeScript mocks as JavaScript by stripping types during copy

`mocklib` is a GitHub-hosted, community-driven mock registry with an `@mocklib` npm organization, a CLI with first-class search, an MCP server for registry-aware tooling, and an LLM agent skill for assistant workflows. The project is organized as a monorepo and uses `oxc` for JavaScript/TypeScript linting and formatting and `rumdl` for Markdown linting and formatting.

## 2. Product definition

### 2.1 What `mocklib` is

`mocklib` is an open-source registry of reusable mocks for JavaScript and TypeScript projects.

It provides:

- A searchable registry of community-contributed mock files
- A CLI that can search, inspect, install, update, diff, and remove mocks
- A trust and validation pipeline for reviewing submitted mocks
- A GitHub-hosted repository and CI system for maintaining registry content
- An MCP server for AI/tool integrations
- An LLM agent skill for registry-aware assistant behavior

### 2.2 Core concept

`mocklib` does **not** work like a normal package manager install.

Instead of installing a dependency into `node_modules`, `mocklib`:

- fetches a selected mock entry from the registry
- copies files into the local project
- optionally tracks the install in a local manifest
- allows updates, diffs, and rollbacks

In addition, `mocklib` can install TypeScript mocks as JavaScript by stripping TypeScript-only syntax during copy. This makes the installed artifact easier to consume in JavaScript-only projects while keeping the registry source authored in TypeScript.

### 2.3 Primary goals

- Make it easy to discover quality mocks for popular libraries
- Reduce boilerplate for setting up tests
- Provide typed, framework-aware mock implementations
- Support a broad range of npm ecosystems
- Keep the install experience safe, deterministic, and transparent
- Scale community contribution without sacrificing trust
- Make the registry accessible to both humans and AI tools
- Support both TypeScript-source installs and JavaScript-emitted installs

## 3. Scope and high-level requirements

### 3.1 Functional requirements

- **REQ-001**: Implement a GitHub-hosted, community-driven mock registry.
- **REQ-002**: Develop a CLI with first-class search capabilities.
- **REQ-003**: Include an MCP server for registry-aware tooling.
- **REQ-004**: Create an LLM agent skill for interacting with the registry.
- **REQ-005**: Use `oxc` for linting and formatting.
- **REQ-006**: Use `rumdl` for Markdown linting and formatting.
- **REQ-007**: Structure the project as a monorepo.
- **REQ-008**: Include packages: `cli`, `core`, `installer`, `registry`, `search`, `scaffold`, `validator`, `mcp-server`, `agent-skill`, and `types`.
- **REQ-009**: Include a `content` directory for mocks, a `docs` directory, and a `.github` directory for workflows.
- **REQ-010**: Support installing TypeScript mocks as JavaScript by stripping TypeScript-only syntax during copy.
- **REQ-011**: Preserve safe module and path semantics when emitting JavaScript, including extension rewriting rules and validation of JS-emittable source.

### 3.2 Non-functional requirements

- Safe-by-default file operations
- Deterministic install and update behavior
- Strong validation and trust boundaries
- Fast search and predictable ranking
- Reviewable community contributions
- CI-enforced quality and security checks
- Structured outputs for machine consumers
- Documentation-first maintenance model
- Deterministic TS-to-JS emission when selected
- No arbitrary code execution during install or emit

## 4. Product architecture

### 4.1 Major subsystems

| Subsystem        | Purpose                                                                            |
| ---------------- | ---------------------------------------------------------------------------------- |
| Registry content | Stores mock definitions, metadata, examples, and tests                             |
| Search index     | Enables fast lookup in CLI, website, MCP, and agent workflows                      |
| CLI              | Search, inspect, install, update, diff, remove, validate, scaffold                 |
| Installer        | Copies files into chosen local directories safely, with optional TS-to-JS emission |
| Validator        | Checks schema, types, paths, tests, JS-emittability, and security policies         |
| Website          | Browsable registry UI with previews and trust signals                              |
| Registry API     | Structured programmatic access to registry data                                    |
| MCP server       | Exposes approved registry tools to AI clients                                      |
| Agent skill      | Defines safe assistant behavior and workflows                                      |
| CI pipeline      | Builds, tests, scans, signs, and publishes content                                 |
| Trust system     | Tracks review state, provenance, and integrity                                     |

### 4.2 Core design principles

- **Copy-first installs**
  - `mocklib` copies files; it does not add runtime package dependencies for the mocks themselves.
- **Copy-and-transform when requested**
  - `mocklib` can emit JavaScript from TypeScript sources by stripping type syntax during install.
- **Typed and explicit**
  - every mock should have TypeScript-first metadata and source.
- **Safe by default**
  - no arbitrary code execution during install or emit.
- **Search-first**
  - discovery should be fast and intuitive.
- **Trust-aware**
  - all content should have visible review and validation status.
- **Deterministic**
  - installs, updates, and outputs should be reproducible.
- **Composable**
  - support one-file mocks, multi-file mock kits, and family bundles.
- **Structured for AI**
  - MCP and agent skill outputs should be predictable and policy-aware.

## 5. Branding, identity, and hosting

### 5.1 Identity

- **Project name:** `mocklib`
- **npm organization:** `@mocklib`
- **GitHub organization:** `mocklib`
- **Public hosting:** GitHub
- **Primary distribution:** npm for the CLI and supporting libraries

### 5.2 Recommended package naming

Use the `@mocklib/*` namespace for packages:

- `@mocklib/cli`
- `@mocklib/core`
- `@mocklib/registry`
- `@mocklib/installer`
- `@mocklib/validator`
- `@mocklib/search`
- `@mocklib/scaffold`
- `@mocklib/types`
- `@mocklib/mcp-server`
- `@mocklib/agent-skill`

### 5.3 Repository model

#### Option A: monorepo

One GitHub repository contains everything:

- CLI
- registry content
- website
- registry API
- validator
- MCP server
- agent skill
- tests
- CI workflows

#### Option B: multi-repo

Separate repositories for content, CLI, website, and tooling.

#### Recommendation

Start with a **monorepo**. It is simpler to govern, test, validate, and release.

## 6. Repository and package layout

### 6.1 Suggested monorepo layout

```text
mocklib/
    apps/
        website/
        registry-api/
    packages/
        cli/
        core/
        installer/
        registry/
        search/
        scaffold/
        validator/
        mcp-server/
        agent-skill/
        types/
    content/
        mocks/
    docs/
    scripts/
    .github/
        workflows/
```

### 6.2 Package responsibilities

| Package                | Responsibility                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| `@mocklib/cli`         | Command-line interface, parsing, prompts, output formatting                                            |
| `@mocklib/core`        | Shared utilities, config loading, manifest parsing, object models                                      |
| `@mocklib/registry`    | Registry reading, indexing, metadata normalization, resolution                                         |
| `@mocklib/search`      | Fuzzy matching, ranking, filters, local and remote query support                                       |
| `@mocklib/installer`   | Safe file copy engine, path resolution, overwrite protection, rollback support, TS-to-JS emission      |
| `@mocklib/validator`   | Schema validation, static analysis hooks, policy checks, content safety checks, JS-emittability checks |
| `@mocklib/scaffold`    | Contribution generation, templates, starter test files                                                 |
| `@mocklib/types`       | Shared TypeScript types and schemas                                                                    |
| `@mocklib/mcp-server`  | MCP tool exposure and AI integrations                                                                  |
| `@mocklib/agent-skill` | Agent prompts, policies, workflow guidance                                                             |

## 7. Content model

### 7.1 Registry unit

The atomic unit of publication is a **mock entry**.

A mock entry can represent:

- a single mock file
- a set of related files
- a package-specific mock bundle
- a framework-specific adapter
- a fixture package
- a helper utility for mocking behavior

Examples:

- `axios` mock for Jest
- `next/navigation` mock for Vitest
- `prisma` mock for Node tests
- `fetch` mock for browser and Node
- `firebase/firestore` fake implementation
- `@aws-sdk/client-s3` test helper
- `react-router` navigation mock

### 7.2 Suggested taxonomy

Every entry can be categorized by multiple dimensions:

- **Target library**
  - the npm package or API being mocked
- **Test framework**
  - Jest, Vitest, Mocha, Bun test, Node test runner, Playwright, Cypress, etc.
- **Mocking library**
  - Jest mocks, Vitest mocks, Sinon, testdouble, etc.
- **Runtime**
  - Node, browser, edge, serverless
- **Purpose**
  - network, routing, filesystem, storage, auth, date/time, database, UI, DOM
- **Strategy**
  - stub, spy, fake, fixture, adapter, contract mock, stateful mock
- **Maturity**
  - experimental, verified, trusted, deprecated
- **Install format**
  - TypeScript source, JavaScript-emitted output, or both

### 7.3 Directory structure for content

```text
content/
    mocks/
        axios/
            jest/
                mock.yaml
                files/
                    axios.mock.ts
                    index.ts
                tests/
                    axios.mock.test.ts
                examples/
                    basic.ts
                    advanced.ts
                README.md
        prisma/
            vitest/
                mock.yaml
                files/
                    prisma.mock.ts
                tests/
                    prisma.mock.test.ts
```

### 7.4 Metadata requirements

Every mock entry should have a metadata file such as `mock.yaml` or `mock.json`.

Minimum fields:

- `id`
- `name`
- `description`
- `targets`
- `frameworks`
- `mockingLibraries`
- `runtime`
- `version`
- `license`
- `authors`
- `maintainers`
- `status`
- `tags`
- `files`
- `installPaths`
- `compatibility`
- `examples`
- `checksums`
- `createdAt`
- `updatedAt`
- `sourceFormat`
- `installFormats`
- `moduleKind`
- `transformRules`

### 7.5 Metadata schema example

```yaml
id: axios-jest-basic
name: Axios Jest Basic Mock
description: Typed axios mock for Jest-based test suites
targets:
  - axios
frameworks:
  - jest
mockingLibraries:
  - jest
runtime:
  - node
license: MIT
version: 1.0.0
status: verified
tags:
  - http
  - network
  - unit-testing
sourceFormat: ts
installFormats:
  - ts
  - js
moduleKind: esm
transformRules:
  stripTypes: true
  stripTypeOnlyImports: true
  stripTypeOnlyExports: true
  rewriteExtensions: true
files:
  - source: files/axios.mock.ts
    destination: tests/mocks/axios.mock.ts
  - source: files/index.ts
    destination: tests/mocks/index.ts
compatibility:
  axios: ">=1.0.0 <2.0.0"
  jest: ">=29 <31"
```

### 7.6 Install path model

Users must be able to choose where files land in their project.

The registry should support:

- a default install destination
- per-file destination mappings
- multiple destination roots
- renaming during install
- framework-specific destination presets
- source-to-output format selection

Examples:

- `tests/mocks/`
- `src/test/mocks/`
- `__mocks__/`
- `test-utils/mocks/`
- `mocks/generated/`

## 8. Search architecture

Search is a first-class feature of `mocklib`.

### 8.1 Search goals

Users should be able to search by:

- library name
- framework name
- tag
- purpose
- runtime
- compatibility
- trust level
- popularity
- text in descriptions and docs
- install format, including `ts` and `js`

### 8.2 Search surfaces

Search should exist in:

- CLI
- website
- registry API
- MCP server
- LLM agent skill
- offline cache, if available

### 8.3 Unified search semantics

All surfaces should agree on:

- result ranking
- trust labels
- compatibility filtering
- version selection
- install previews
- local cache behavior
- source format and output format filtering

### 8.4 Ranking signals

Rank results using a combination of:

- exact target match
- exact package name match
- framework compatibility
- trust level
- number of files or completeness
- usage popularity
- recency
- validation quality
- whether the entry includes examples and tests
- whether the entry supports JavaScript output cleanly

### 8.5 CLI search behavior

`mocklib search` should support:

- fuzzy matching
- tag filters
- trust filters
- framework filters
- format filters
- result limiting
- JSON output
- interactive selection

#### Example commands

```bash
mocklib search axios
mocklib search prisma --framework vitest
mocklib search "next navigation" --trusted
mocklib search fetch --json
mocklib search firestore --limit 5
mocklib search axios --format js
```

### 8.6 Search result format

Typical result display should include:

- mock ID
- target library
- short description
- framework support
- trust status
- version
- install hint
- whether JavaScript output is available

Example:

```text
axios-jest-basic     Typed Axios mock for Jest     verified   v1.0.0   js, ts
axios-vitest-typed   Typed Axios mock for Vitest   trusted    v1.2.3   ts
```

### 8.7 Offline search cache

The CLI should optionally cache a signed registry index locally so users can search without network access.

That cache should contain:

- mock metadata
- summaries
- tags
- compatibility info
- hashes
- trust status
- install format support

It should **not** need to contain the full file contents to be useful.

## 9. CLI specification

### 9.1 CLI goals

The CLI is the main user entry point.

It should:

- search the registry
- inspect entries
- install mocks into selected folders
- update and diff installed mocks
- remove or rollback installed content
- validate local project configuration
- scaffold new contributions
- optionally publish or prepare content for review
- install mocks as TypeScript or as JavaScript

### 9.2 Recommended command surface

- `mocklib search <query>`
- `mocklib view <mock-id>`
- `mocklib add <mock-id>`
- `mocklib update <mock-id>`
- `mocklib remove <mock-id>`
- `mocklib diff <mock-id>`
- `mocklib list`
- `mocklib validate`
- `mocklib doctor`
- `mocklib init`
- `mocklib scaffold`
- `mocklib publish`

### 9.3 Command behavior

#### `search`

Search registry entries.

Important flags:

- `--framework <name>`
- `--tag <tag>`
- `--trusted`
- `--verified`
- `--json`
- `--limit <n>`
- `--offline`
- `--format ts|js`

#### `view`

Show full metadata, file tree, compatibility, examples, and trust information.

#### `add`

Install files into the user’s chosen folder(s).

Important flags:

- `--dest <path>`
- `--map <source:dest>`
- `--dry-run`
- `--force`
- `--backup`
- `--yes`
- `--json`
- `--format ts|js`
- `--strip-types`
- `--rewrite-extensions`

#### `update`

Update an installed mock to a newer version.

Should support:

- exact version pinning
- patch/minor upgrades
- preview diff
- conflict handling
- preserving or changing output format during update

#### `remove`

Remove installed files recorded in the manifest.

#### `diff`

Show differences between installed files and the registry version.

#### `validate`

Validate local content or a contribution directory.

#### `doctor`

Check local environment, project conventions, and registry setup.

#### `scaffold`

Generate a new contribution starter structure.

#### `publish`

Prepare a mock entry for contribution or release.

## 10. Installation semantics

### 10.1 Copy-and-transform install model

The CLI should copy mock files from the registry into the user’s project.

It should not:

- add runtime package dependencies to the app
- execute contributor code at install time
- download and run arbitrary scripts
- mutate files outside approved install roots

When the user requests JavaScript output, the installer should perform a safe type-stripping transform during copy. This is a source-to-output conversion step, not an execution step.

### 10.2 TypeScript-to-JavaScript output mode

The JS output mode exists for users who want to consume TypeScript-authored mocks in JavaScript-only projects or want emitted `.js`, `.mjs`, or `.cjs` files in their repo.

The transform should:

- remove type annotations
- remove interfaces and type aliases
- remove generic parameters
- remove `import type` and `export type`
- remove `as` type assertions and `satisfies` where safe
- preserve runtime code and comments where practical
- rewrite file extensions when requested
- validate that the emitted result is valid JavaScript

The transform should **not** silently execute or evaluate contributor code.

### 10.3 Extension and module handling

The installer should support predictable extension rewriting:

- `.ts` to `.js`
- `.mts` to `.mjs`
- `.cts` to `.cjs`

Rules should be explicit and visible in previews.

Module handling should be conservative:

- Preserve ESM syntax when the source is authored as ESM
- Do not rewrite module systems implicitly unless the entry or user explicitly requests it
- If a source file depends on TypeScript-only runtime emit features that cannot be safely stripped, fail with a clear diagnostic unless a supported prebuilt variant exists

### 10.4 Destination control

The user must be able to control the destination.

Support:

- one directory for all files
- multiple destination roots
- per-file mapping
- rename rules
- project presets
- output-format-specific destination presets

### 10.5 Safety checks during install

The installer must verify:

- destinations stay inside the project root
- no path traversal is possible
- no absolute destination paths unless explicitly allowed
- no unsafe symlink following
- no overwriting without confirmation or `--force`
- file permissions are not escalated unexpectedly
- emitted JS file extensions are consistent with the selected output mode
- the entry is compatible with the selected output mode

### 10.6 Install manifest

Each project should optionally keep a local manifest, for example:

- `.mocklib/installed.json`

This should track:

- installed entry ID
- installed version
- file hashes
- destination paths
- timestamps
- install options
- output format
- transform rules used
- local edits or drift

This manifest enables:

- `update`
- `diff`
- `remove`
- rollback
- integrity checks

### 10.7 Preview semantics

Install preview should show:

- source files
- emitted or copied destination paths
- whether type stripping is enabled
- any extension rewrite
- compatibility
- trust level
- metadata
- any install warnings

Example preview:

```text
files/axios.mock.ts -> tests/mocks/axios.mock.js
files/index.ts      -> tests/mocks/index.js
transform           -> strip TS types, rewrite .ts to .js
warnings            -> ESM preserved; no runtime transpilation performed
```

## 11. MCP server specification

### 11.1 Primary purpose

The MCP server should expose `mocklib` as a structured tool layer that other AI systems can safely consume.

### 11.2 Core MCP capabilities

The MCP server should support tools such as:

- `search_mocks`
- `get_mock`
- `list_frameworks`
- `list_targets`
- `preview_install`
- `validate_mock`
- `compare_versions`
- `get_install_paths`
- `generate_scaffold`
- `get_trust_status`
- `get_compatibility_matrix`
- `preview_js_emit`

### 11.3 MCP server design principles

- **Read-first**
  - most operations should be read-only
- **Explicit write actions**
  - install or scaffold operations should be separate and clearly scoped
- **Structured outputs**
  - return predictable JSON-shaped data
- **No arbitrary execution**
  - the server should not execute contributor code unsafely
- **Policy-aware**
  - it should surface warnings for untrusted or deprecated entries
- **Format-aware**
  - it should indicate whether a mock can be safely emitted as JS

### 11.4 Recommended MCP transport

Support whichever transport is most appropriate for your ecosystem, but prioritize:

- local developer usage
- IDE integrations
- agent-based workflows
- future compatibility with remote hosting if needed

### 11.5 MCP server use cases

- a coding assistant asking, “What’s the best mock for `axios` in Vitest?”
- an IDE plugin previewing install targets
- a contributor asking the agent to scaffold a new mock entry
- a maintainer auditing risky contributions
- an assistant generating a safe install plan without writing files directly
- an assistant asking whether a TS mock can be emitted as JS

## 12. LLM agent skill specification

### 12.1 Purpose

The `mocklib` agent skill should provide the assistant with domain rules for working with the registry.

### 12.2 Skill responsibilities

The skill should teach the agent how to:

- interpret user intent around test mocking
- search the registry effectively
- prefer trusted or verified content when appropriate
- explain tradeoffs between mocks, stubs, fakes, and spies
- recommend install folders based on the project structure
- avoid unsafe install assumptions
- advise on compatible framework and library combinations
- choose JS output when the user is working in a JavaScript-only project
- explain the difference between TypeScript source and emitted JavaScript output

### 12.3 Skill behaviors

The skill should include guidance such as:

- when to recommend `search` vs `view`
- how to handle ambiguous framework requests
- how to present install plans safely
- how to explain version compatibility
- how to avoid suggesting unreviewed or risky entries by default
- when to recommend `--format js`
- when to warn that a mock is not safely JS-emittable

### 12.4 Skill output expectations

The assistant should be able to produce:

- registry recommendations
- install instructions
- scaffold suggestions
- compatibility explanations
- update and diff summaries
- security warnings when relevant
- TS-to-JS install guidance when requested

### 12.5 Skill packaging

You can implement the skill as:

- a prompt/system instruction bundle
- a tool-use policy layer
- a reference document for supported workflows
- optional examples for common tasks

## 13. Registry workflow model

### 13.1 Search becomes multi-channel

Search should now be available through:

- CLI
- website
- registry API
- MCP server
- LLM agent skill

That means the registry index must be designed for consistent results across all entry points.

### 13.2 Unified preview semantics

A mock preview should show:

- source files
- destination paths
- compatibility
- trust level
- metadata
- any install warnings
- whether the output format is TS or JS
- whether type stripping is applied

This should be consistent whether the request comes from:

- the CLI
- the MCP server
- the website
- an LLM assistant

### 13.3 Contribution lifecycle

1. Contributor finds or scaffolds a new mock entry
2. Contributor adds metadata, files, examples, and tests
3. Local validation is run
4. PR is opened on GitHub
5. CI validates the submission
6. Maintainers review the content
7. Approved changes are merged
8. Registry index is rebuilt
9. Website, API, CLI cache, and other indices are refreshed

## 14. Tooling and code quality

### 14.1 `oxc` for linting and formatting

Use `oxc` as the primary JavaScript/TypeScript linting and formatting toolchain where appropriate.

#### Why `oxc`

- fast
- modern
- TypeScript-aware
- good fit for a monorepo with a lot of source files
- strong developer experience in CI and local development

#### Recommended usage

Use `oxc` for:

- JS/TS linting
- JS/TS formatting
- import hygiene
- common code-quality enforcement
- consistency checks for the CLI, MCP server, registry core, and tooling packages

#### What should be covered

- TypeScript source
- JavaScript source
- config files where supported
- generated source that should be normalized before release

### 14.2 `rumdl` for Markdown linting and formatting

Use `rumdl` as the standard Markdown linting and formatting tool.

#### Why `rumdl`

- strong markdown-oriented workflow
- good fit for docs-heavy open source projects
- keeps contribution docs, registry pages, and READMEs consistent

#### What should be covered

- README files
- contribution guides
- security docs
- registry entry documentation
- changelogs
- markdown-based templates
- release notes

### 14.3 Additional code quality checks

- TypeScript compiler validation
- schema validation for JSON/YAML
- import hygiene and style enforcement
- consistent package and workspace boundaries
- API surface checks
- generated-file normalization
- emit-validity checks for JavaScript output

## 15. Validation and static analysis

Security and quality validation must be layered.

### 15.1 Validation phases

#### Phase 1: schema validation

- required fields are present
- field types are correct
- values are in allowed enums
- install paths are safe and normalized
- JS output support is declared when applicable

#### Phase 2: TypeScript validation

- `tsc --noEmit`
- strict compiler settings
- avoid type holes in public mock APIs

#### Phase 3: linting and formatting

- `oxc` lint/format for JS/TS
- `rumdl` for Markdown
- schema checks for YAML/JSON

#### Phase 4: security scanning

- Semgrep
- CodeQL
- secret scanning
- dependency audit
- license scanning

#### Phase 5: policy checks

- banned APIs
- path traversal defense
- network access restrictions
- shell command restrictions
- top-level side effects review
- JS-emittability validation

### 15.2 Banned or high-risk patterns

Flag or reject content that uses:

- `eval`
- `new Function`
- `child_process`
- shell interpolation
- hidden network calls
- filesystem access outside approved mock behavior
- unknown dynamic imports
- unsafe globbing against user home directories
- global prototype mutation without justification

### 15.3 Static analysis rules

Use custom rules to detect:

- malicious install path manipulation
- suspicious base64 blobs
- credential probing
- environment variable exfiltration
- hidden execution in import side effects
- unreviewed runtime branching based on host state
- TS constructs that cannot be safely emitted to JS without additional runtime transforms

### 15.4 Sandboxed execution

Any tests that run contributor code must be isolated:

- containerized or sandboxed CI jobs
- no access to secrets
- restricted network access
- limited CPU and memory
- strict timeouts
- only workspace-mounted filesystem access

## 16. Trust and security model

### 16.1 Threat model

Treat all community contributions as untrusted until validated.

Potential threats include:

- malicious source code in a mock
- path traversal in destination mappings
- code that attempts to exfiltrate secrets during test execution
- unsafe build scripts
- tampered registry artifacts
- compromised CI credentials
- dependency supply-chain attacks
- malicious examples disguised as docs
- invalid TS-to-JS emit assumptions causing unexpected runtime behavior

### 16.2 Security principles

- **No execution during install**
- **Strict file-path validation**
- **Checksums for published files**
- **Provenance for releases**
- **Sandboxed test execution**
- **Human review for sensitive changes**
- **Minimal trust by default**
- **Explicit approval for JS emission on entries that use advanced TS features**

### 16.3 Artifact integrity

Every registry release should produce:

- content hashes
- signed registry index
- provenance attestations
- reproducible build metadata if possible

### 16.4 Review policy

Require manual review for:

- new high-usage mocks
- install path logic changes
- metadata schema changes
- security-sensitive mocks
- mocks that interact with environment, filesystem, timers, or network in unusual ways
- entries that add or change JS emission support
- entries that rely on any TS syntax beyond simple type erasure

## 17. Website and registry UI

### 17.1 Website purpose

The website should help users:

- discover mocks
- compare alternatives
- inspect code before install
- understand trust level
- get copy-paste install commands
- see whether JS output is available

### 17.2 Essential pages

- home
- search/browse
- mock detail
- contributor guide
- security policy
- changelog
- install docs
- trust and review status page
- deprecation page

### 17.3 Detail page contents

Each mock page should show:

- name and ID
- summary
- target package
- supported frameworks
- examples
- file tree
- install command
- compatibility matrix
- version history
- trust status
- maintainer list
- changelog
- available install formats
- JS emission notes, if applicable

## 18. Testing strategy

### 18.1 Test layers

#### Unit tests

For:

- path resolution
- manifest parsing
- metadata schema validation
- search ranking
- install diffing
- version handling
- CLI command parsing
- TS-to-JS stripping rules
- extension rewriting rules

#### Integration tests

For:

- registry retrieval
- local install into temp directories
- update and rollback behavior
- manifest persistence
- cache behavior
- cross-platform path normalization
- JS emission to a temp project structure

#### End-to-end tests

For:

- search → view → add
- search → install into custom folder → diff
- scaffold → validate → publish flow
- install multiple mocks into different destination roots
- install TS source as JS and verify resulting files parse successfully

#### Snapshot tests

For:

- CLI output
- help text
- generated metadata pages
- tree previews
- source-to-destination previews

Use snapshots carefully and only for deterministic output.

### 18.2 Mock package tests

Each submitted mock should include tests proving:

- expected API shape
- typing correctness
- realistic behavior
- edge cases
- compatibility with its target framework
- examples compile or run correctly
- the mock can be emitted to JS if it declares JS support

### 18.3 Registry contract tests

These should ensure:

- metadata schema remains stable
- CLI can read registry entries
- index generation stays deterministic
- install manifests remain compatible
- checksum verification works
- JS emission metadata is honored correctly

### 18.4 MCP server tests

Add tests for:

- tool schema correctness
- tool response shape
- search results
- install preview generation
- invalid input handling
- trust and policy warnings
- read-only safety boundaries
- JS-emission preview responses

### 18.5 Agent skill tests

Use scripted evaluation scenarios:

- mock discovery queries
- ambiguous user requests
- compatibility questions
- install destination selection
- unsafe request refusal
- update and diff explanations
- choosing JS install mode for a JS-only project

These tests should verify that the assistant:

- uses registry data correctly
- avoids unsafe recommendations
- prefers trusted content appropriately
- produces useful, structured guidance
- warns when a mock cannot be safely emitted to JS

### 18.6 Content linting tests

Because `mocklib` is documentation-heavy, add tests ensuring:

- Markdown files pass `rumdl`
- code samples remain valid where possible
- docs reference current CLI commands
- registry metadata docs stay synchronized with schema

## 19. CI/CD design on GitHub

### 19.1 CI goals

CI should protect the integrity of the registry while enabling fast community contributions.

### 19.2 Recommended workflow stages

#### Stage 1: formatting and linting

- `oxc` lint/format for JS/TS
- `rumdl` lint/format for Markdown
- schema validation for JSON/YAML
- config consistency checks

#### Stage 2: type checking

- TypeScript type checks
- strict compiler settings
- public API validation

#### Stage 3: security scanning

- secret scanning
- Semgrep
- CodeQL
- dependency auditing
- license checking

#### Stage 4: tests

- unit tests
- integration tests
- CLI tests
- MCP server tests
- registry contract tests
- end-to-end install flows
- JS-emission validation tests

#### Stage 5: build and publish

- registry index build
- website build
- CLI package build
- MCP server package build
- artifact checksum generation
- provenance output

### 19.3 Trust boundaries in GitHub Actions

Use separate job classes:

- **PR jobs**
  - no secrets
  - minimal permissions
  - restricted token access
- **Main branch jobs**
  - can publish releases
  - can sign artifacts
  - can deploy website
- **Manual release jobs**
  - require maintainer approval

### 19.4 Branch protection

Recommended protections:

- required status checks
- required reviews
- CODEOWNERS on sensitive directories
- signed commits preferred
- restricted merge permissions
- no force-push to protected branches

## 20. Dependencies

### 20.1 Core dependencies

| Dependency     | Purpose                                        |
| -------------- | ---------------------------------------------- |
| `pnpm`         | Package management and workspace orchestration |
| Git            | Source control                                 |
| GitHub Actions | CI/CD                                          |
| `oxc`          | JS/TS linting and formatting                   |
| `rumdl`        | Markdown linting and formatting                |

### 20.2 Supporting dependencies

Potential supporting tools may include:

- TypeScript
- schema validation libraries
- testing frameworks
- Semgrep
- CodeQL
- dependency audit tooling
- provenance/signing tools
- a deterministic TS syntax stripper or AST-based emitter

## 21. File inventory

### 21.1 Key files

| File                             | Purpose                          |
| -------------------------------- | -------------------------------- |
| `mocklib-implementation-plan.md` | This canonical planning document |
| `package.json`                   | Project configuration            |
| `.github/workflows/`             | CI/CD workflows                  |
| `content/mocks/`                 | Registry content                 |
| `docs/`                          | Documentation and policies       |

## 22. Alternatives

### 22.1 Alternative repository model

- **ALT-001**: Use a multi-repo structure instead of a monorepo.

Tradeoff:

- more decoupling, but much more operational overhead

### 22.2 Alternative tooling

- **ALT-002**: Use alternative tools for linting and formatting.

Tradeoff:

- may be more familiar to contributors, but `oxc` and `rumdl` are better aligned with the stated project direction

## 23. Risks and assumptions

### 23.1 Risks

- **RISK-001**: Integration challenges between the MCP server and the LLM agent skill.
- **RISK-002**: Adoption of `oxc` and `rumdl` may require additional setup and learning.
- **RISK-003**: Community contribution quality may vary significantly.
- **RISK-004**: Path safety and trust verification logic may become complex.
- **RISK-005**: Search ranking quality may be difficult to tune without good metadata.
- **RISK-006**: TS-to-JS emission may fail on entries that use unsupported TypeScript runtime constructs.
- **RISK-007**: JavaScript output expectations may vary across ESM and CommonJS projects.

### 23.2 Assumptions

- **ASSUMPTION-001**: The monorepo structure will be sufficient for the project's needs.
- **ASSUMPTION-002**: Contributors will follow metadata and validation conventions.
- **ASSUMPTION-003**: Registry content can be validated and packaged deterministically.
- **ASSUMPTION-004**: AI integrations should remain read-first and policy-aware.
- **ASSUMPTION-005**: Most TS mocks can be authored in a transform-safe subset suitable for JS emission.

## 24. Governance model

### 24.1 Roles

- core maintainers
- domain maintainers
- security reviewers
- documentation reviewers
- code owners
- release managers

### 24.2 Review requirements

At minimum:

- one maintainer review for ordinary changes
- two approvals or security sign-off for sensitive changes
- code owner approval for install logic, validation logic, or security policy changes

### 24.3 Abuse prevention

Mitigate low-quality or malicious contributions by:

- requiring tests for new entries
- requiring schema completeness
- blocking suspicious patterns automatically
- rate-limiting spammy submissions
- labeling entries that lack enough review

## 25. Local developer experience

### 25.1 Contributor tooling

Provide commands for contributors:

- `pnpm mocklib:scaffold`
- `pnpm mocklib:validate`
- `pnpm mocklib:test`
- `pnpm mocklib:lint`
- `pnpm mocklib:build`
- `pnpm mocklib:preview`

### 25.2 Scaffold generator

The scaffold tool should create:

- metadata file
- source file skeleton
- tests
- README
- example usage
- minimal CI-ready layout
- optional JS-emission hints in metadata

### 25.3 Fast feedback loop

Contributors should be able to:

- create a new mock in minutes
- validate locally before PR
- preview install destinations
- preview JS output before installation
- run the same checks locally that CI will run

## 26. Updated MVP scope

### 26.1 MVP should include

- registry schema
- CLI search
- CLI install
- website search and preview
- MCP server with a small, safe tool set
- agent skill documentation
- `oxc` lint/format workflow
- `rumdl` markdown workflow
- GitHub Actions CI
- trust and validation pipeline
- local install manifest
- safe file copying
- JavaScript output mode for TypeScript mocks, at least for the supported transform-safe subset

### 26.2 MVP can defer

- advanced remote MCP hosting
- complex multi-agent orchestration
- telemetry
- sophisticated popularity-based ranking
- automated code generation beyond scaffolding
- advanced runtime transpilation beyond type stripping
- CJS rewriting for all possible TS sources

### 26.3 MVP should not include yet

- automatic code generation from target libraries
- execution of contributor code outside sandboxed CI
- complex multi-repo publishing
- advanced telemetry
- overly broad heuristics that reduce trust

## 27. Suggested roadmap

### Phase 1: foundation

Deliver:

- monorepo structure
- metadata schema
- core installer
- CLI search/view/add
- local manifest
- basic validator
- basic website

### Phase 2: quality controls

Deliver:

- scaffold generator
- PR templates
- stronger schema checks
- lint/type/test CI
- trust levels
- install diffing and updates
- JS output mode with type stripping for supported entries

### Phase 3: scale

Deliver:

- better search ranking
- broader library coverage
- offline cache
- richer filtering
- compatibility matrices
- more robust update/rollback support

### Phase 4: security hardening

Deliver:

- provenance attestation
- signed registry indexes
- stronger static analysis
- policy engine for banned APIs
- sandboxed test execution
- security review workflows
- stricter JS-emission validation

### Phase 5: ecosystem maturity

Deliver:

- governance model
- domain maintainers
- deprecation system
- enterprise-friendly policies
- stable release channels

## 28. Final recommendation

The best shape for `mocklib` is:

- **GitHub-hosted monorepo**
- **`@mocklib` npm organization**
- **CLI with search as a first-class command**
- **MCP server for AI/tool integrations**
- **LLM agent skill for registry-aware assistance**
- **`oxc` for JS/TS linting and formatting**
- **`rumdl` for Markdown linting and formatting**
- **copy-only local installs by default**
- **copy-and-transform installs for TS-to-JS output**
- **strict validation and security controls**
- **trusted, reviewable community contributions**

This gives `mocklib` a clean user experience while preserving the controls needed for a community-sourced code ecosystem.

## 29. Related specifications and further reading

- [mocklib Technical Specification](https://example.com/mocklib-spec)
- [oxc Documentation](https://example.com/oxc-docs)
- [rumdl Documentation](https://example.com/rumdl-docs)

## 30. Canonical phase/task plan

### Phase 1: Project setup

- **GOAL-001**: Set up the monorepo structure and initialize the project.

| Task     | Description                                                                                                                              | Completed | Date |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------: | ---- |
| TASK-001 | Initialize the monorepo structure with `pnpm` and Git.                                                                                   |           |      |
| TASK-002 | Set up the `cli`, `core`, `installer`, `registry`, `search`, `scaffold`, `validator`, `mcp-server`, `agent-skill`, and `types` packages. |           |      |
| TASK-003 | Create the `content`, `docs`, and `.github` directories.                                                                                 |           |      |

### Phase 2: MCP server and agent skill

- **GOAL-002**: Develop the MCP server and LLM agent skill for registry-aware tooling and interaction.

| Task     | Description                                                           | Completed | Date |
| -------- | --------------------------------------------------------------------- | --------: | ---- |
| TASK-004 | Design and implement the MCP server for exposing registry operations. |           |      |
| TASK-005 | Develop the LLM agent skill for interacting with the registry.        |           |      |

### Phase 3: CLI and core functionality

- **GOAL-003**: Implement the CLI with first-class search and core functionality.

| Task     | Description                                                                                                         | Completed | Date |
| -------- | ------------------------------------------------------------------------------------------------------------------- | --------: | ---- |
| TASK-006 | Develop the CLI with search, view, add, update, remove, and diff commands.                                          |           |      |
| TASK-007 | Implement core functionality for the registry and installer, including JavaScript emission from TypeScript sources. |           |      |

### Phase 4: Linting and formatting

- **GOAL-004**: Integrate `oxc` for linting and formatting, and `rumdl` for Markdown linting and formatting.

| Task     | Description                                                         | Completed | Date |
| -------- | ------------------------------------------------------------------- | --------: | ---- |
| TASK-008 | Set up `oxc` for linting and formatting JavaScript/TypeScript code. |           |      |
| TASK-009 | Set up `rumdl` for Markdown linting and formatting.                 |           |      |

### Phase 5: Testing and CI/CD

- **GOAL-005**: Implement testing and CI/CD pipelines.

| Task     | Description                                                                                 | Completed | Date |
| -------- | ------------------------------------------------------------------------------------------- | --------: | ---- |
| TASK-010 | Write unit, integration, and end-to-end tests for the CLI, MCP server, and LLM agent skill. |           |      |
| TASK-011 | Set up GitHub Actions for CI/CD pipelines.                                                  |           |      |

## 31. Final note

This document is intended to serve as the single source of truth for the `mocklib` implementation plan, product architecture, registry model, AI integration strategy, tooling choices, CI policy, and delivery roadmap.

The updated install-as-JS capability should be treated as a first-class feature, not an afterthought: users can keep TypeScript source in the registry while choosing JavaScript output at install time, with type syntax stripped during copy under strict validation and safety rules.

If you want, I can next turn this into one of these:

- a polished `README.md`
- a formal `docs/spec.md`
- a JSON Schema for the mock metadata
- a GitHub Actions workflow set
- a package-by-package monorepo bootstrap plan

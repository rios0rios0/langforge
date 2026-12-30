# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file is not edited by hand. Every change writes its own fragment under
`.changes/unreleased/` with [chlog](https://github.com/luizjhonata/chlog), and a release compiles
the pending fragments into a version section here — so two branches each adding an entry no
longer touch the same lines, and a rebase that used to conflict on this file now conflicts on
nothing.

## [Unreleased]

## [1.2.1] - 2026-12-30

### Changed

- changed the Go module `github.com/rios0rios0/testkit` from `v0.3.11` to `v0.4.0`

## [1.2.0] - 2026-12-23

### Added

- added `.github/CODEOWNERS` naming `@rios0rios0` the code owner of every path, so the code-owner review the default branch requires needs the owner's approval

### Changed

- changed the Go module `github.com/rios0rios0/testkit` from `v0.3.10` to `v0.3.11`

## [1.1.16] - 2026-12-16

### Changed

- changed the Go module `github.com/rios0rios0/testkit` from `v0.3.9` to `v0.3.10`
- changed the Go version from `1.27.4` to `1.27.5`

## [1.1.15] - 2026-12-09

### Changed

- refreshed `AGENTS.md`, `.github/copilot-instructions.md` and `CONTRIBUTING.md` to state that every `make` target comes from a rios0rios0/pipelines checkout at `SCRIPTS_DIR`, and dropped the unused testify suites from the documented test framework
- updated the shared ignore rules of `rios0rios0/pipelines` in `.gitignore`

## [1.1.14] - 2026-12-02

### Removed

- removed the prohibited `unit` build tag from the 28 unit test files, so a plain `go test ./...`, IDE runs and the linter now see all 49 tests (229 with subtests), and fixed the 33 lint findings this made visible in them: parallel subtests, unused parameters, an unnamed helper result, a `require` assertion and an external test package for the version fetchers

## [1.1.13] - 2026-11-18

### Changed

- changed the Go module `github.com/rios0rios0/testkit` from `v0.3.8` to `v0.3.9`

## [1.1.12] - 2026-11-16

### Changed

- changed the Go module `github.com/rios0rios0/testkit` from `v0.3.7` to `v0.3.8`
- changed the Go version from `1.27.3` to `1.27.4`

## [1.1.11] - 2026-11-04

### Changed

- changed the Go module `github.com/rios0rios0/testkit` from `v0.3.6` to `v0.3.7`
- changed the Go module `go.yaml.in/yaml/v3` from `v3.0.5` to `v3.0.6`
- moved the agent instructions from `CLAUDE.md` to `AGENTS.md`, keeping a `CLAUDE.md` that imports it, pointed the code-review skill at `AGENTS.md`, and corrected the ecosystem table, architecture and Go version in `README.md` and `CONTRIBUTING.md`

## [1.1.10] - 2026-10-21

### Changed

- changed the Go module `github.com/rios0rios0/testkit` from `v0.3.5` to `v0.3.6`
- changed the Go version from `1.27.2` to `1.27.3`

## [1.1.9] - 2026-10-14

### Changed

- changed the Go module `github.com/rios0rios0/testkit` from `v0.3.4` to `v0.3.5`
- changed the Go version from `1.27.1` to `1.27.2`

## [1.1.8] - 2026-10-07

### Changed

- changed `.gitignore` to carry the block `make gitignore` generates from the shared pipeline, so the reports `make sast` writes under `reports/`, the CodeQL database a failed scan leaves behind and the other files the pipeline writes into the working tree are ignored instead of waiting to be committed

## [1.1.7] - 2026-09-09

### Changed

- changed the Go module dependencies to their latest versions

## [1.1.6] - 2026-09-08

### Changed

- changed both `chlog new` examples in the AI-assistant instruction block of `CLAUDE.md` and `.github/copilot-instructions.md` to `--body '<past-tense description>'`: changelog bodies here are written in simple past tense, and the body is single-quoted because it carries backticks that a double-quoted shell argument would command-substitute, and added the line telling the reader to write an apostrophe inside the single-quoted body as `'\''`, since bodies here carry possessives, and switched the 5 other hand-written `chlog new` examples in `.github/copilot-instructions.md`, `CONTRIBUTING.md`, `.github/pull_request_template.md`, `.github/pull_request_template/default.md`, and `.github/skills/code-review/SKILL.md` to the same single-quoted body argument

## [1.1.5] - 2026-09-07

### Changed

- extracted the per-language build validators and runtime managers into shared `toolchain.BuildValidator` and `toolchain.RuntimeManager` implementations configured with each language's commands and `toolchain.SDK` description

## [1.1.4] - 2026-09-03

### Changed

- changed the Go module dependencies to their latest versions

## [1.1.3] - 2026-09-02

### Changed

- changed the Go version to `1.27.1` and updated all module dependencies

## [1.1.2] - 2026-08-29

### Changed

- changed the Go module dependencies to their latest versions

## [1.1.1] - 2026-08-28

### Changed

- changed the Claude workflows to call the reusable workflows in `rios0rios0/pipelines` instead of `rios0rios0/.github`, which is where every other reusable workflow and composite action already lives, and renamed them to `claude-review.yaml` and `claude-mention.yaml`, matching the `reusable-claude-review.yaml` / `reusable-claude-mention.yaml` definitions they call
- changed the Go module dependencies to their latest versions

### Fixed

- restored the `.changes/unreleased/` directory with a `.gitkeep`, so the release tooling keeps recognising this project as [`chlog`](https://github.com/luizjhonata/chlog)-based after a release consumes the last fragment. Git tracks files rather than directories, so the bump commit that removed the final fragment removed the directory too, and the next run read the empty `[Unreleased]` section as "nothing to release"
- restored the `id-token: write` permission on both Claude workflow callers. Without it the caller grants less than the reusable workflow declares, which GitHub rejects before the job starts -- runs ended in `startup_failure`. The action needs the scope because `setupGitHubToken()` exchanges a GitHub OIDC token for the GitHub App token it posts with, unless a `github_token` is passed explicitly.

### Removed

- removed the unused `id-token: write` permission from the Claude workflow callers, and changed `claude-review.yaml`'s display name to `Claude Review` so it matches its file name and its `Claude Mention` sibling. `anthropics/claude-code-action` needs `id-token: write` only for workload identity federation or the Bedrock / Vertex / Foundry OIDC paths; these authenticate with `claude_code_oauth_token`, so the scope allowed minting OIDC tokens for any audience without ever being used.

## [1.1.0] - 2026-08-26

### Added

- added a tailored `code-review` skill under `.github/skills/` so GitHub Copilot reviews changes against the [rios0rios0/guide](https://github.com/rios0rios0/guide/wiki) standards and this repository's own load-bearing invariants

### Changed

- changed the changelog to [chlog](https://github.com/luizjhonata/chlog) fragments: a change now writes its own YAML file under `.changes/unreleased/` through `chlog new --kind <Kind> --body "..."`, and `CHANGELOG.md` is GENERATED from them at release time by `chlog batch auto && chlog merge`. That is the one thing a single shared file cannot do — two branches each adding an entry no longer touch the same lines, so a rebase that used to conflict on `CHANGELOG.md` now conflicts on nothing. The `[Unreleased]` section was empty, so nothing had to be carried across. AutoBump already reads the fragments directly, so the release flow is unchanged.

### Fixed

- corrected the pull request template checklist to run `make test`, since plain `go test` matches no unit tests behind the `unit` build tag
- fixed the `main` pipeline, which every repository's `sast:gitleaks` job had been failing since the code-review skill landed: the skill's own security bullet listed credential prefixes verbatim to warn against writing them, and the scanner's second pass matches those prefixes on their own, so the warning tripped the rule it was describing. The bullet now names the vendors instead, and the commit that carried the original wording is allowlisted by fingerprint in `.gitleaksignore`, because the scan walks the whole history reachable from `HEAD` and no edit at the tip can clear a past commit. No credential was ever committed.

## [1.0.4] - 2026-08-25

### Changed

- changed the Go module dependencies to their latest versions

## [1.0.3] - 2026-08-24

### Changed

- changed the Go version to `1.27.0` and updated all module dependencies
- refreshed `.github/copilot-instructions.md` to cover the Dart/Flutter and `java` packages and the `repositories.CompositeProvider` composition pattern, replacing the outdated embedded `Provider` struct guidance

## [1.0.2] - 2026-08-17

### Changed

- changed the Go module dependencies to their latest versions

## [1.0.1] - 2026-08-16

### Changed

- changed the Go module dependencies to their latest versions

## [1.0.0] - 2026-08-14

### Added

- added `.dart` to the extension classifier and registered the provider **ahead of Node** in the default registry. Detection returns the first provider that matches, and a Flutter web project often keeps a `package.json` for its JavaScript tooling while nothing but Dart uses a `pubspec.yaml` — so the more specific marker has to be offered first, and a test pins that ordering
- added `BumpBuildNumber`, which carries a Flutter build number across a release and increments it (`1.0.0+1` → `1.1.0+2`), preserving zero padding (`2.10.2+021002` → `2.11.0+021003`) and passing a non-numeric suffix through untouched. Google Play and App Store Connect reject an upload whose build number did not increase, so dropping or freezing it would turn a version bump into a release that cannot ship; a manifest without one keeps none, which is what pub.dev packages want
- added `repositories.CompositeProvider` and `cmdexec.CapturedVersion`, and moved every provider onto them. The nine `Provider` structs were identical, their nine `FilesChanged` methods byte-identical, and seven `RuntimeManager.CurrentVersion` methods differed only in a binary name and a regex — so the new Dart provider could not be written without either duplicating all of it again or extracting it. Each ecosystem now contributes only its own parts, and the merge that resolves the ambiguous `FilesChanged` promotion is written and tested once instead of nine times. `csharp` and `node` keep their own `CurrentVersion`: those genuinely differ, trimming whole output and stripping a `v` prefix rather than matching a pattern
- added a `java` package holding the JDK runtime manager that the Java/Gradle and Java/Maven providers share. The two ecosystems differ in their build tool, not in their SDK, its version manager, or the command that reports its version, so their runtime managers were identical apart from the command that starts an application — which is now the one thing each supplies
- added a Dart provider covering Flutter as well, since both declare the same `pubspec.yaml`. `IsFlutter` is the single place that distinguishes them — from one manifest, `flutter pub` and `flutter analyze` are selected for a Flutter project and `dart pub`/`dart analyze` for a plain package, because resolving a Flutter project with the bare Dart toolchain cannot satisfy its SDK-sourced packages
- added a line-oriented `pubspec.yaml` version writer rather than a YAML round-trip, because a pubspec routinely records why each dependency was chosen in comments between the entries and re-serialising the document would discard every one of them. Verified against `medhub-tech/frontend-dart`: the rewrite changes the single version line and leaves the file byte-identical elsewhere

### Changed

- changed the Go version to `1.26.6` and updated all module dependencies

### Removed

- **BREAKING CHANGE:** removed `javagradle.RuntimeManager` and `javamaven.RuntimeManager` along with their constructors, which the shared `java.RuntimeManager` replaces. Both providers report the same SDK as before
- **BREAKING CHANGE:** removed the nine per-ecosystem `Provider` structs, which `repositories.CompositeProvider` replaces. `NewProvider()` still exists in every language package and now returns `*repositories.CompositeProvider`, so registering a provider is unchanged; only code that named a concrete type (`golang.Provider`, `dart.Provider`, …) has to change

## [0.6.11] - 2026-07-14

### Changed

- changed the Go module dependencies to their latest versions

## [0.6.10] - 2026-07-13

### Changed

- changed the Go module dependencies to their latest versions

## [0.6.9] - 2026-07-10

### Changed

- changed the Go version to `1.26.5` and updated all module dependencies

### Security

- replaced `secrets: inherit` with an explicit `CLAUDE_CODE_OAUTH_TOKEN` secret in the Claude workflow callers, following the least-privilege principle

## [0.6.8] - 2026-06-03

### Changed

- changed the Go version to `1.26.4` and updated all module dependencies

## [0.6.7] - 2026-05-19

### Changed

- changed the Go module dependencies to their latest versions
- refreshed `.github/copilot-instructions.md` to add missing `StartCommand()` and `StopCommand()` methods to the `RuntimeManager` interface table

## [0.6.6] - 2026-05-08

### Changed

- changed the Go version to `1.26.3` and updated all module dependencies

## [0.6.5] - 2026-05-01

### Changed

- changed the Go module dependencies to their latest versions

## [0.6.4] - 2026-04-29

### Changed

- changed the Go module dependencies to their latest versions

## [0.6.3] - 2026-04-28

### Changed

- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to document Ruby provider, `BuildValidator`/`RuntimeManager` interfaces, `LanguageProviderFull` composite, `versions/` package, and corrected package names (`javagradle`/`javamaven`, `cmdexec`)

## [0.6.2] - 2026-04-16

### Changed

- changed the Go module dependencies to their latest versions

## [0.6.1] - 2026-04-15

### Changed

- changed the Go version to `1.26.2` and updated all module dependencies

## [0.6.0] - 2026-04-14

### Added

- added Ruby language provider with detection (`Gemfile`, `*.gemspec`), version reading/writing (`.gemspec` and `VERSION` file), dependency reading, `bundle update` integration, `BuildValidator`, and `RuntimeManager`

## [0.5.0] - 2026-03-23

### Added

- added `BuildValidator` implementations for all languages (Go, Node, Python, Java/Gradle, Java/Maven, C#, Terraform)
- added `LanguageProviderFull` composite interface combining validation and runtime management
- added `RunOutput` method to `cmdexec.Runner` interface for capturing command stdout
- added `RuntimeManager` implementations for all languages with version detection and manager commands
- added `RuntimeManager` interface for SDK/runtime detection and installation commands

## [0.4.0] - 2026-03-17

### Added

- added `httptest`-based unit tests for `fetchJSON`, `fetchEndOfLifeLatest`, and all version fetcher selection/filtering logic

### Changed

- changed `fetchJSON` and `fetchEndOfLifeLatest` to accept an injectable `*http.Client` parameter for testability

### Fixed

- fixed `FetchLatestJavaVersion` returning 404 by switching from the non-existent `/api/java.json` endpoint to `/api/amazon-corretto.json` on endoflife.date

## [0.3.1] - 2026-03-14

### Changed

- changed the Go module dependencies to their latest versions

## [0.3.0] - 2026-03-12

### Added

- added `NewFileChecker`, `IsGlobPattern`, and `ExtractExtension` utilities in `pkg/support/fileutil/` to enable building remote-compatible `FileChecker` instances from custom callbacks, eliminating the need for consumers to reimplement glob-vs-exact dispatch
- added `VersionFetcher` type and `FetchLatestGoVersion`, `FetchLatestNodeVersion`, `FetchLatestPythonVersion`, `FetchLatestJavaVersion`, `FetchLatestTerraformVersion` helpers in `pkg/infrastructure/versions/` for fetching latest stable versions from public APIs

### Changed

- changed `fetchJSON` to limit response body size via `io.LimitReader` to prevent memory blowups from misbehaving endpoints
- changed `fetchJSON` to respect caller-provided context deadlines instead of hard-coding an HTTP client timeout
- changed `isActiveEOL` to compare dates in UTC and treat the EOL date as inclusive
- changed the Go version to `1.26.1` and updated all module dependencies

## [0.2.0] - 2026-03-09

### Added

- added `DockerfileDetector` for detecting repositories containing Dockerfile files
- added `LanguagePipeline` and `LanguageDockerfile` constants for CI/CD and container ecosystem detection
- added `PipelineDetector` for detecting repositories with GitHub Actions workflows and Azure DevOps pipeline templates

## [0.1.0] - 2026-03-06

### Added

- added `*.hcl` to Terraform detector's detection files
- added `DetectWith` standalone function that runs detection against any `FileChecker`
- added `DetectWithChecker` and `DetectAllWithChecker` methods to `LanguageRegistry` for remote-compatible detection
- added `FileChecker` function type to enable pluggable file existence checks (local filesystem or remote API)
- added `LanguageJava` and `LanguageYAML` constants to `Language` type
- added `LanguageRegistry` with auto-detection logic
- added `LocalFileChecker` constructor that creates a `FileChecker` backed by the local filesystem
- added `NewDefaultRegistry` convenience constructor pre-populated with all built-in language providers
- added `requirements.txt` to Python detector's detection files
- added file extension classifier with `ClassifyFileByExtension` and `ClassifyFilesByExtension` functions
- added implementations for Go, Node/TypeScript, Python, Java/Gradle, Java/Maven, C#, and Terraform
- added initial library scaffold with language abstraction layer
- added language detection, version reading/writing, and dependency management interfaces
- added support packages for file utilities and command execution

### Changed

- changed the Go version to `1.26.0` and updated all module dependencies
- refactored all 7 language detectors to use `DetectWith` internally, eliminating duplicated detection logic

### Fixed

- fixed `FilesChanged` ambiguity on all `Provider` structs by adding explicit disambiguation between `VersionWriter` and `DependencyUpdater`
- fixed `funcorder` findings by reordering constructors before methods in all 7 language provider files
- fixed `godoclint` findings by using proper doc comment link syntax
- fixed `govet` shadow findings by eliminating variable shadowing in 8 dependency reader/writer files
- fixed `mnd` finding by extracting magic number constant in Go dependency reader
- fixed `noctx` finding by using context-aware command execution in `cmdexec` package
- fixed `staticcheck` and `revive` package naming findings by renaming `java_gradle` to `javagradle`, `java_maven` to `javamaven`, and `exec` to `cmdexec`
- fixed `unparam` finding by removing always-nil error return from `resolveRefTagLine` in Terraform dependency updater

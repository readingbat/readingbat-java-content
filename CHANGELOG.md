# Changelog

All notable changes to this repository are documented here.

The format is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
`1.0.0` is the first tagged release; everything below it predates tagging and is
grouped by date and milestone rather than semantic version. The content tracks
the [readingbat-core](https://github.com/readingbat/readingbat-core) platform, so
many entries reflect dependency and toolchain upgrades.

## [Unreleased]

## [1.5.0] - 2026-12-31

Moves to readingbat-core 3.10.0, a security release, and leaves the common-utils version to
readingbat-core. No challenge content changed.

### Changed
- Bumped `version` in `gradle.properties` to `1.5.0`.

- Upgraded readingbat-core and readingbat-kotest `3.8.0` → `3.10.0`. 3.10.0 is a security release:
  in readingbat-core 1.3.0 through 3.9.0, a crafted link to a class summary could run script in the
  account of the teacher who opened it. Since 3.9.0, a server with `contentCachingEnabled` and
  `dbmsEnabled` on checks its content repos every 10 minutes by default, so a push to `master` here
  can go live without a restart. Kotlin (`2.5.0`), Ktor (`3.6.3`), Kotest (`6.3.0`), the build
  tools, and the JVM toolchain (**25**) are unchanged.

- `README.md`, `CLAUDE.md`, and `llms.txt` describe how a push reaches a production server, and
  where the `com.pambrose.common.util` classes come from.

### Removed

- The direct `core-utils` dependency and its `utils` catalog version. readingbat-core brings
  core-utils in at the version it is built on (`6.2.0` for 3.10.0), so the two can no longer drift
  apart. `Content.kt` and the Java challenges that import `ArrayUtils` still compile against it.

## [1.4.0] - 2026-12-20

Moves to readingbat-core 3.8.0, whose prometheus-proxy 4.11.0 is a security release, and
fixes the test log so stderr reaches the console. No challenge content changed.

### Changed
- Bumped `version` in `gradle.properties` to `1.4.0`.

- Bumped `readingbat-core` / `readingbat-kotest` 3.7.0 → 3.8.0, whose prometheus-proxy 4.11.0 is a security release, and `core-utils` 5.5.0 → 6.1.0, the common-utils version readingbat-core 3.8.0 is built on: 6.x isn't binary compatible with 5.x, so the two move together. Kotest 6.2.7 → 6.3.0 and Ktor 3.6.2 → 3.6.3 match what readingbat-core 3.8.0 brings.

- Upgraded the build tools: kotlinter `5.7.0` → `6.0.0`, which moves ktlint `1.8.0` → `2.0.0`,
  and detekt `2.0.0-alpha.7` → `2.0.0-alpha.8`. Both pass on the existing sources with no
  changes. Kotlin (`2.5.0`), kotlin-logging (`8.0.7`), the versions plugin (`0.67.0`), and the
  JVM toolchain (**25**) are unchanged.

- Upgraded the Gradle wrapper `9.9.3` → `9.9.4`. The wrapper jar and scripts are unchanged.

### Fixed

- Test stderr now shows in the console. `testLogging` listed `STANDARD_ERROR` and then set `showStandardStreams = false`, which removes both stream events, so anything a test wrote to stderr reached only the JUnit XML report.

## [1.3.0] - 2026-12-02

Retires the Kotlin scripting pin that 1.2.0 introduced, now that the platform ships a
scripting runtime that frees its memory. No challenge content changed.

### Changed
- Bumped `version` in `gradle.properties` to `1.3.0`.

- Dropped the Kotlin scripting pin: the `kotlin-scripting` catalog version and `configureScripting()`,
  which held the runtime scripting jars at `2.4.10`. readingbat-core 3.7.0 brings them at Kotlin
  `2.5.0`, whose JSR-223 engine frees each script state again: on a 2 GB heap, `ContentTests`
  levels off near 600 MB after GC on `2.5.0`, as on `2.4.10`, where `2.4.21` runs out of memory in
  the Kotlin sweep. Under CI's default 512 MB test heap, the sweep peaks at 343 MB after GC. The
  Kotlin sweep is slower on `2.5.0`, about 17 s against 11 s.

- Upgraded dependencies: readingbat-core `3.5.0` → `3.7.0`, Kotlin `2.4.21` → `2.5.0`,
  common-utils `5.1.1` → `5.5.0`, kotlin-logging `8.0.4` → `8.0.7`, Ktor `3.6.0` → `3.6.2`,
  Kotest `6.2.5` → `6.2.7`, detekt `2.0.0-alpha.6` → `2.0.0-alpha.7`, and the Gradle versions
  plugin `0.66.0` → `0.67.0`. kotlinter (`5.7.0`) and the JVM toolchain (**25**) are unchanged.

- Upgraded the Gradle wrapper `9.8.1` → `9.9.3`. The wrapper scripts are unchanged.

- `CLAUDE.md`, `README.md`, and `llms.txt` no longer describe the pin. They record why it
  existed, and `CLAUDE.md` names `ContentTests` as the check for each new Kotlin version.

## [1.2.0] - 2026-10-13

Dependency upkeep, and the memory fix that the new Kotlin scripting runtime made
necessary. No challenge content changed.

### Changed
- Bumped `version` in `gradle.properties` to `1.2.0`.

- Upgraded dependencies: readingbat-core `3.4.0` → `3.5.0`, Kotlin `2.4.10` → `2.4.21`,
  common-utils `3.2.2` → `5.1.1`, and the Gradle versions plugin `0.64.0` → `0.66.0`.
  Ktor (`3.6.0`), Kotest (`6.2.5`), kotlinter (`5.7.0`), detekt (`2.0.0-alpha.6`), and the
  JVM toolchain (**25**) are unchanged.

- Upgraded the Gradle wrapper `9.7.1` → `9.8.1`, which also regenerates `gradlew.bat`.

- `gradle.properties` turns the Gradle configuration cache on, and gives the Gradle and
  Kotlin daemons a 6 GB heap with `-XX:+HeapDumpOnOutOfMemoryError`.

- `make versions` now prints only the dependencies with newer versions, any that
  could not be checked, and a pending Gradle upgrade, via a custom `outputFormatter`
  on `dependencyUpdates` in `build.gradle.kts`. The new `make versions-all` target
  passes `--output-formatter=plain` for the plugin's full report, which also lists
  every dependency already up to date.

- Held the runtime Kotlin scripting jars (`kotlin-scripting-*`, `kotlin-compiler-embeddable`,
  `kotlin-daemon-embeddable`, `kotlin-script-runtime`) at `2.4.10` through a new
  `kotlin-scripting` catalog version, applied by `configureScripting()` to the runtime and
  test classpaths only; the project itself builds with Kotlin `2.4.21`. From Kotlin
  `2.4.20` on, the JSR-223 engine never disposes a script state's compiler environment, so
  each state keeps about 27 MB reachable. readingbat-core `3.5.0`, which brings in the
  `2.4.21` scripting jars, resets its pooled engine after every Kotlin challenge, so
  `ContentTests` ran out of heap partway through the Kotlin sweep, even with a 2 GB heap.

## [1.1.0] - 2026-09-21

Test-reliability and dependency upkeep. No challenge content changed.

### Changed
- Bumped `version` in `gradle.properties` to `1.1.0`.

- Upgraded dependencies: readingbat-core `3.3.1` → `3.4.0`, Ktor `3.5.1` → `3.6.0`,
  Kotest `6.2.3` → `6.2.5`, kotlinter `5.6.0` → `5.7.0`, detekt `2.0.0-alpha.5` →
  `2.0.0-alpha.6`, and the Gradle versions plugin `0.57.0` → `0.64.0`. Kotlin stays at
  `2.4.10`, common-utils at `3.2.2`, and the JVM toolchain at **25**.

- Upgraded the Gradle wrapper `9.6.1` → `9.7.1`.

- Split the `Test all challenges` case in `ContentTests` into per-language `Test all Java
  challenges` and `Test all Kotlin challenges`. `testApplication` wraps `runTest`, whose
  default timeout is 60s, and verifying every challenge in one body ran close enough to
  that budget to time out on a slow CI runner. The shared assertions moved into a
  `verifyAllChallenges` helper, and a failure now names the language that broke.

- Gave the two challenge sweeps an explicit 5-minute timeout. They now await
  `runTestApplication` directly instead of calling `testApplication`, which is
  `runTestWithRealTime { runTestApplication(..) }` — that wrapper is what imposes
  `runTest`'s 60s default, and a Kotest timeout cannot raise it. Awaiting the inner
  function inside the (already coroutine-based) Kotest body leaves the declared timeout
  as the only governing limit.

### Added
- `Per-language tests cover every challenge` guard, so adding a language to `Content.kt`
  fails the suite rather than silently leaving its challenges untested.

- `.gitattributes`, which the repository had never had. `* text=auto` normalizes stored
  blobs to LF regardless of a contributor's `core.autocrlf`, `*.jar` is pinned `binary`,
  and the Gradle wrapper scripts get explicit endings: `/gradlew` stays `eol=lf` and
  `*.bat` becomes `eol=crlf`. `gradlew.bat` had been committed with LF endings, which
  `cmd.exe` mis-parses around labels and multi-line `set` blocks — CI is Linux-only, so
  that would only ever have surfaced on a contributor's Windows checkout. `.editorconfig`
  already declared `end_of_line = lf`, but that governs editors, not Git.
  `git add --renormalize .` was a no-op, so no existing blob changed.

## [1.0.1] - 2026-08-01

Documentation-only release. No content, dependency, or build-logic changes.

### Fixed
- `llms.txt` reported the JVM toolchain as **17**; the catalog has been on **25** since
  the JDK 25 bump. It now points at the `jvm` key in `gradle/libs.versions.toml` instead
  of restating a version that can drift.
- `llms.txt` listed a `make versioncheck` target that does not exist. The target is
  `make versions`.

### Changed
- Bumped `version` in `gradle.properties` to `1.0.1`.
- `llms.txt` now lists Makefile targets (with a pointer to `make help` as the
  authoritative list) rather than raw `gradlew` invocations, and records detekt and
  kotlinter as CI-enforced.
- `llms.txt` documents the challenge naming contract and the Kotlin `returnType`
  requirement, and gained a Versioning section pointing at `CHANGELOG.md` and
  `RELEASE_NOTES.md`.

### Added
- Note in `CLAUDE.md` that notable changes belong in `CHANGELOG.md`.
- Versioning section in `README.md`.

## [1.0.0] - 2026-08-01

First tagged release. Establishes a baseline at the current state of the content
repository; the sections below record the history that led here.

### Changed
- Bumped the Gradle JVM toolchain to **25**, and matched CI's JDK to it so lint and
  tests run on the same Java version the build targets (#16).
- Upgraded the Gradle wrapper `9.5.1` → `9.6.1`.
- Upgraded dependencies: readingbat-core `3.1.8` → `3.3.1`, common-utils `2.9.0` → `3.2.2`,
  Kotest `6.1.11` → `6.2.3`, Kotlin `2.4.0` → `2.4.10`, Ktor `3.5.0` → `3.5.1`,
  kotlinter `5.5.0` → `5.6.0`, detekt `2.0.0-alpha.3` → `2.0.0-alpha.5`, and the
  versions plugin `0.54.0` → `0.57.0`.
- Moved the versions plugin id from `com.github.ben-manes.versions` to
  `io.github.ben-manes.versions` (#17).
- Refactored `build.gradle.kts` into `configure*` extension functions, switched the
  fat jar to Ktor's `fatJar` block, and added the unused-return-value checker to
  production compilation (#16).
- Trimmed `CLAUDE.md` down to guidance that cannot be derived from the repo itself (#17).

### Fixed
- Updated the correct-answers test for the readingbat-kotest `3.2.1` API, where
  `Challenge.correctAnswers` became a suspend function rather than a property (#16).

### Removed
- Dropped the obsolete Heroku `heroku` and `logs` Makefile targets (#16).

## 2026-06 — Tooling polish

### Changed
- Reworked the Makefile: added a self-documenting `help` target and cleaned up the build targets (#14).

## 2026-05 — CI, linting, and package conventions

### Added
- CI workflow that runs tests and lint on every push and pull request (#13).
- Lint and format tooling: detekt static analysis and kotlinter formatting, wired into the build (#12).

### Changed
- Renamed packages to camelCase for idiomatic consistency (#12).
- Centralized the Gradle and JVM versions in `gradle/libs.versions.toml` (#11).
- Refreshed build configuration and documentation (#10).
- Upgraded the Gradle wrapper to `9.5.0`.

## 2026-04 — Namespace migration

### Changed
- Migrated packages off the `com.github` namespace to the project's own namespaces.
- Bumped readingbat-core through `3.1.1` → `3.1.2` → `3.1.4`, plus Kotlin, Ktor, common-utils, and the versions plugin.
- Cleaned up `.gitignore`.

### Added
- `readingbat-kotest` test dependency for challenge validation helpers.

## 2026-03 — Major content expansion & pedagogy

### Added
- **126 new challenges across 15 new topics**, spanning both Java and Kotlin groups
  (including Kotlin scope functions, fold/reduce, zip/partition, collection transformations,
  ranges, null safety, when expressions, and string templates).
- Pedagogical `@desc` hints on every challenge file so students see guidance in the UI.
- Project guidance files: `CLAUDE.md` and `llms.txt`.

### Changed
- Reordered groups by difficulty — warmups first, then easiest to hardest.
- Rewrote the test suite to Kotest `StringSpec` `init {}` style.
- Bumped readingbat-core to `3.0.4`, then `3.0.5`.
- Upgraded the Gradle wrapper to `9.4.0` / `9.4.1`; enabled the Gradle daemon,
  configure-on-demand, and build caching.
- Simplified `ContentServer`.

### Fixed
- Corrected challenge metadata and assorted bugs.
- Normalized blank-line spacing above `@desc` in Kotlin challenge files.

## 2025 — Build modernization

### Changed
- Converted the Groovy `build.gradle` to Kotlin DSL (`build.gradle.kts`) and adopted a
  Gradle version catalog (`gradle/libs.versions.toml`).
- Upgraded to Kotlin `2.2.x`, Ktor `3.x`, and Kotest `6.0.0`.
- Upgraded the Gradle wrapper to `9.0.0`.
- Changed the group ID to `com.github.pambrose.readingbat`.
- Bumped readingbat-core into the `2.1.x` line.

## 2024 — Kotlin 2.x and Ktor 3

### Changed
- Upgraded Kotlin `2.0.0` → `2.1.0`.
- Adopted Ktor `3.0.1`.
- Upgraded readingbat-core to `2.0.0`.

## 2021–2023 — Ongoing maintenance

### Added
- `funcSum` exercises.

### Changed
- Upgraded Kotlin from `1.5.0` through the `1.9.x` line.
- Upgraded readingbat-core to `1.11.1` and beyond.
- Updated package names and cleaned up the build script.
- Regular dependency ("jar") refreshes.

### Fixed
- Assorted typos and Java challenge corrections.

## 2020-11 — Test suite

### Added
- `ContentTests.kt` — a Kotest suite that validates every challenge through a Ktor
  test host (empty answers report `NOT_ANSWERED`, wrong answers `INCORRECT`, correct
  answers `CORRECT`).
- Dedicated test content.

## 2020-04 — Initial release

### Added
- Initial content repository built on the `readingBatContent` DSL in `Content.kt`.
- First Java challenge groups: warmups, boolean expressions, math operations, if/switch
  statements, for/while/nested loops, string and character operations, arrays, and recursion.
- Gitpod configuration and the Code Runner setup for local development.
- Apache License 2.0.

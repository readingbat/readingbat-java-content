# ReadingBat Java Content

Java and Kotlin programming challenges for the [ReadingBat](https://github.com/readingbat/readingbat-core)
platform. This repository defines the challenge content that the ReadingBat server
renders as interactive coding exercises — it is not a standalone application.

More than 200 challenges are organized into 25 groups (14 Java, 11 Kotlin), ordered
by difficulty from warmups through recursion, lambdas, and collection transformations.

## Getting Started

Requires a JDK compatible with the Gradle JVM toolchain. The toolchain version is
centralized in `gradle/libs.versions.toml` (the `jvm` key); Gradle will provision it
automatically.

```bash
./gradlew build -x test         # Compile without running tests
./gradlew run                   # Start the content server on http://localhost:8080
./gradlew --rerun-tasks check   # Run all tests
./gradlew test --tests "ContentTests"           # Run a single test class
./gradlew test -Dkotest.filter.tests="<name>"   # Filter Kotest cases by name
```

A `Makefile` wraps the common tasks — run `make` (or `make help`) to see them all:

```bash
make build          # Compile without tests
make tests          # Run all tests
make lint           # Run kotlinter + detekt
make format         # Format Kotlin sources with kotlinter
make cc             # Continuous compilation (watches for changes)
make run            # Start the content server locally (port 8080)
make uberjar        # Build fat jar at build/libs/server.jar
make uber           # Build the uberjar and run it
make versions       # List dependencies with newer versions
make versions-all   # Full dependency report, up-to-date dependencies included
```

When running locally, challenge files are loaded directly from disk (via
`FileSystemSource`), so edits are picked up on reload without a rebuild. Production
builds load content from this GitHub repository instead.

A push to `master` can go live without a release. A production server with
`contentCachingEnabled` and `dbmsEnabled` on checks for changed content every 10 minutes by
default, and serves the new version once it has evaluated the challenges that changed. Run
`make tests` before merging.

## Challenge Structure

Each challenge is a standalone source file with a `main()` that prints expected
outputs. Those output lines become the answer key for the exercise.

**Java** (`src/main/java/<package>/`):
```java
// @desc Determine if one value is less than another with the **<** operator.
public class LessThan {
    public static boolean compare(int val1, int val2) {
        return val1 < val2;
    }
    public static void main(String[] args) {
        System.out.println(compare(4, 6));   // true
        System.out.println(compare(12, 8));  // false
    }
}
```

**Kotlin** (`src/main/kotlin/<package>/`):
```kotlin
fun doubleIt(i: Int): Int = i * 2

fun main() {
    println(doubleIt(5))   // 10
    println(doubleIt(10))  // 20
}
```

The `@desc` comment (markdown-aware) provides the challenge description shown to
students. Kotlin challenges require an explicit `returnType` (e.g. `IntType`,
`StringType`, `IntListType`) when registered.

All challenges are registered in `src/main/kotlin/Content.kt` using the
`readingBatContent` DSL, either individually via `challenge("ClassName")` or in bulk
via `includeFiles` / `includeFilesWithType` glob patterns.

## Content Catalog

**Java groups** — Warmup 1 & 2, Boolean Expressions, Math Operations, If Statements,
Switch Statements, For Loops, While Loops, String Operations, Character Operations,
Arrays, Nested Loops, Recursion, and 2D Arrays.

**Kotlin groups** — String Templates, When Expressions, Ranges, Null Safety, Lambda
Intro, Misc Lambdas, Strings, Collection Transformations, Fold and Reduce, Zip and
Partition, and Scope Functions.

## Project Layout

```
src/main/kotlin/Content.kt        # Central DSL declaring all challenges by language/group
src/main/kotlin/ContentServer.kt  # Server entry point (delegates to readingbat-core)
src/main/java/<package>/*.java     # Java challenge files
src/main/kotlin/<package>/*.kt     # Kotlin challenge files
src/main/resources/application.conf # HOCON server config (content, site, Ktor settings)
src/test/kotlin/ContentTests.kt    # Kotest suite validating every challenge
gradle/libs.versions.toml          # Centralized dependency & toolchain versions
.gitattributes                     # Line-ending normalization (LF in-repo, CRLF for *.bat)
```

## Tech Stack

- Kotlin / JVM, Gradle (Kotlin DSL) with a version catalog
- [readingbat-core](https://github.com/readingbat/readingbat-core) — the platform library (from Maven Central).
  It also brings in common-utils, the source of the `com.pambrose.common.util` imports.
- Kotlin's JSR-223 scripting runtime, which computes the Kotlin challenges' answers, comes from
  readingbat-core at its Kotlin version. Kotlin 2.4.20 and 2.4.21 never released a script's compiler
  environment, and the challenge sweep ran out of heap, so this repo held the runtime at 2.4.10 until
  readingbat-core 3.7.0 moved it to 2.5.0.
- Ktor test host + Kotest — challenge validation
- detekt + kotlinter — static analysis and formatting

## Testing

`ContentTests.kt` uses Kotest `StringSpec` to validate every challenge against a Ktor
test host: empty answers must report `NOT_ANSWERED`, wrong answers `INCORRECT`, and the
expected outputs `CORRECT`.

The catalog is swept one language at a time — `Test all Java challenges` and `Test all
Kotlin challenges` — sharing a `verifyAllChallenges` helper, so a failure names the
language that broke. Both sweeps declare an explicit 5-minute timeout and await
`runTestApplication` directly; `testApplication` wraps it in `runTest`, whose 60-second
default a Kotest timeout cannot raise. Because those two cases name `content.java` and
`content.kotlin` explicitly, a `Per-language tests cover every challenge` guard fails the
suite if a language added to `Content.kt` is left uncovered.

A CI workflow runs the tests and lint on JDK 25 for every push and pull request.

## Versioning

The repository ran untagged from its 2020 launch until `1.0.0`, which marks a baseline
rather than a feature milestone. Releases are tagged without a `v` prefix, and the
current version is tracked in `gradle.properties`.

## Documentation

- [CHANGELOG.md](CHANGELOG.md) — dated history of notable changes
- [RELEASE_NOTES.md](RELEASE_NOTES.md) — narrative summary of major milestones
- [CLAUDE.md](CLAUDE.md) — guidance for AI-assisted development
- `llms.txt` — machine-readable project summary

## License

Apache License 2.0. See [LICENSE](LICENSE).

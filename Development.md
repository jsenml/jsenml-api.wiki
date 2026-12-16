# Development

## Building

```shell
./gradlew              # default tasks: spotlessApply build
./gradlew build        # compile, test, check formatting, coverage
./gradlew spotlessApply
```

The build uses a JDK 25 toolchain (provisioned by Gradle if missing); the versions are set by `internal.java.toolchain`,
`internal.java.target` and `internal.java.test-target` in `gradle.properties`. The main sources are compiled with
`--release 8`, so the library works on Java 8, while tests are compiled with `--release 17`, as JUnit 6
requires it. `module-info.java` lives in `src/main9/java` and is compiled with Java 9 into
`META-INF/versions/9` of a multi-release JAR, so the library is a JPMS module on Java 9+. Tests run on the JVM that
Gradle itself runs on, so starting Gradle on Java 17, 21 or 25 verifies the library on that runtime - which is what CI
does.

Main sources are therefore limited to Java 8: no `List.of`, `var`, records, switch expressions or pattern matching;
`Immutables` provides immutable lists.

## Project layout

*   `src/main/java`, `src/main9/java` - the library and its module descriptor.
*   `src/test/java` - tests and `RfcExamples` with the examples of RFC 8428.
*   `build-logic/` - convention plugins (`internal.java-library-convention`, `internal.mrjar-module-info-convention`,
    `internal.errorprone-convention`, `internal.kover-convention`, `internal.publishing-convention`, ...).
*   `docs/` - these pages.

Versions of all dependencies are in `gradle/libs.versions.toml`.

## Code quality

*   **Formatting:** Spotless with google-java-format for Java. Run `spotlessApply` instead of formatting by hand; `build`
    fails on unformatted code.
*   **Static analysis:** Error Prone with NullAway. Packages are `@NullMarked` (JSpecify), nullable types are annotated
    explicitly.
*   **Coverage:** Kover.
*   **Javadoc:** every public type and method is documented, including overrides.

## Testing

JUnit 6 and AssertJ; test methods are named `givenX_whenY_thenZ`. Serialization of the model is covered by
`SerializationTest`.

## CI

GitHub Actions:

*   `ci.yml` - runs Gradle on Java 17, 21 and 25 (compilation always uses the JDK 25 toolchain, tests run on the Java
    Gradle runs on) on pushes and pull requests to `main` and `release/**` branches, and weekly. Changes in `docs/` alone
    do not trigger it. Pull requests of Dependabot are approved and set to auto-merge (squash) once the build passes.
*   `wiki.yml` - publishes `docs/` to the wiki on pushes to `main` that change `docs/`, see below.

Dependabot updates GitHub Actions and direct Gradle dependencies monthly, skipping major versions and the Gradle
wrapper.

## Publishing

The module is not published to any remote repository. `./gradlew publishToMavenLocal` installs it to the local Maven
repository.

## Architecture decisions

Decisions not to do something that looks obvious, and why, are recorded in `docs/adr/`:

*   [1. Accept any Base Version in resolve][adr-1]
*   [2. Keep record order in resolve][adr-2]
*   [3. Base Value becomes the value of a record without one][adr-3]

Read them before proposing one of these changes; if a decision changes, add a new record instead of editing the old one.
Differences from RFC 8428 are listed in [RFC Conformance](./RFC-Conformance), keep it up to date.

## Documentation

*   `README.md` - a short overview with a few minimal use cases.
*   `docs/` - the full documentation, published to the GitHub wiki by the `wiki.yml` workflow: `docs/README.md` becomes
    the wiki's Home page, `_Sidebar.md` and `_Footer.md` its sidebar and footer, and `./Page.md` links are rewritten to
    wiki links. Link files outside `docs/` with absolute GitHub URLs, as the wiki has no access to the repository tree.

The sync is one-way: every publish replaces the wiki with `docs/`. Before the first publish, create any page in the
wiki manually, as the wiki's Git repository exists only after that. Update the pages in the same change as the behavior
they describe.

[adr-1]: https://github.com/jsenml/jsenml-api/blob/main/docs/adr/0001-accept-any-base-version.md

[adr-2]: https://github.com/jsenml/jsenml-api/blob/main/docs/adr/0002-keep-record-order-in-resolve.md

[adr-3]: https://github.com/jsenml/jsenml-api/blob/main/docs/adr/0003-base-value-without-value-field.md

# Development

## Building

```shell
./gradlew              # default tasks: spotlessApply build
./gradlew build        # compile, test, check formatting, coverage
./gradlew spotlessApply
```

The build uses a JDK 25 toolchain (provisioned by Gradle if missing). The main sources are compiled with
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
*   `build.gradle.kts` - the whole build: Java and multi-release JAR setup, ErrorProne with NullAway, Kover, changelog,
    publishing and Spotless.
*   `CHANGELOG.md` - notable changes, see [Changelog](#changelog).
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

*   `ci.yml` - on pushes and pull requests to `main` and `release/**` branches, weekly and manually: Gradle on Java 17,
    21 and 25 (compilation always uses the JDK 25 toolchain, tests run on the Java Gradle runs on). Pull requests always
    run the build, pushes only when code or build files change (`src`, `gradle/**`, `*.gradle.kts`, `gradle.properties`,
    the Gradle wrapper, `ci.yml`); a push that changes `CHANGELOG.md` alone runs `verifyChangelog` instead, which the
    build includes. Pull requests of Dependabot are approved and set to auto-merge (squash) once the build passes.
*   `wiki.yml` - publishes `docs/` to the wiki on pushes to `main` that change `docs/`, see below.
*   `release.yml` - releases the library, started manually from `main` or from a `release/vX.Y.x` branch, see
    [Releasing](#releasing).

Dependabot updates GitHub Actions and direct Gradle dependencies weekly, skipping major versions and the Gradle
wrapper.

## Changelog

Notable changes are listed in [`CHANGELOG.md`](https://github.com/jsenml/jsenml-api/blob/main/CHANGELOG.md) in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format and managed with the
[Gradle Changelog Plugin](https://github.com/JetBrains/gradle-changelog-plugin). Add an item to the matching group of
the `[Unreleased]` section in the same change as the behavior it describes. Every entry starts with a capital letter and
ends with a period, an exclamation mark or a question mark, also when wrapped to more lines; `verifyChangelog`, which `check` (and so `build`) depends on,
fails with the line number of an entry that does not.

The [release workflow](#releasing) does this on its own. To release by hand, turn `[Unreleased]` into the released
version and commit the result before tagging:

```shell
./gradlew -Pversion=<version> patchChangelog
```

The task adds a `## [<version>] - <date>` section with the unreleased items, leaves a new empty `[Unreleased]` section
and updates the comparison links at the end of the file. The command is the same for every release, also when nothing
was added to `[Unreleased]`: the plugin skips a release without notes, so the build then supplies the note
`- No notable changes.` under `### Changed`. Notes written in `[Unreleased]`, or given explicitly with `--release-note`,
are never replaced. Notes of a version, for example for a GitHub release, are printed by:

```shell
./gradlew getChangelog --project-version=<version> --no-header --console=plain -q
./gradlew getChangelog --unreleased --no-header --console=plain -q
```

The version has to be given explicitly (`-Pversion`) for `patchChangelog`, as `gradle.properties` holds only the
placeholder `SNAPSHOT`, which is never changed: releases pass the version with `-Pversion`.

## Releasing

The `Release` workflow (`release.yml`) is started manually (`workflow_dispatch`) on `main` or on a `release/vX.Y.x`
branch, with two inputs. `bump` chooses the part of the version to increment: `patch`, `minor` or `major`. `mode`
chooses what is released: `FINAL`, `RELEASE_CANDIDATE` or `MILESTONE`. The new version is computed from the git tags
`vX.Y.Z`, the version in `gradle.properties` is only a placeholder:

*   on `main` it is the highest final tag with the chosen part incremented; the first release increments `0.0.0`,
*   on `release/vX.Y.x` only `patch` is allowed and the base is the highest tag `vX.Y.*`.

A release candidate and a milestone of that version get the suffix `-RCn` or `-Mn`, where `n` is the next free number
(`1.3.0-M1`, `1.3.0-M2`, ..., `1.3.0-RC1`). They can be released only from `main`, for the `minor` and `major` bump, and
a milestone cannot follow a release candidate of the same version. They do not change the changelog, so there is no
release commit: the tag is set on the current commit of the branch, the GitHub release is marked as a pre-release,
never as the latest one, and its notes are the entries of the `[Unreleased]` section. The final release then moves
all of them to its own section.

Branches `release/vX.Y.x` are created by hand, usually from the tag of the release that needs patches. A version line
that has its branch is released only from it: `main` refuses a release whose major and minor version belong to an
existing `release/vX.Y.x` branch, so after creating `release/v1.2.x` on `v1.2.0`, `main` can no longer release `1.2.1`,
only `1.3.0` or `2.0.0`. The workflow is a chain of jobs, each of which needs the previous one:

1.  `resolve` fails early if the branch is not `main` or `release/vX.Y.x`, `bump` is not `patch` on a release branch,
    the line has no release yet, `main` releases a line that has its release branch, a milestone or a release candidate
    is not allowed (see above), or the tag already exists. Otherwise it computes the version. It also fails when the
    tags cannot be listed, instead of computing a version from nothing.
2.  `verify` builds the library with that version (`./gradlew -Pversion=X.Y.Z build publishToMavenLocal`). Nothing is
    created before it succeeds, so a broken branch is never tagged.
3.  `release-commit` patches the changelog, see [Changelog](#changelog), and verifies it, in the commit
    `Release X.Y.Z`; a milestone and a release candidate skip this.
4.  `tag` tags the release commit `vX.Y.Z` (the current commit for a milestone and a release candidate) with
    `tools/tagrelease` and pushes the tag. A tag that already points to that commit is left alone, so the job can be
    repeated after a push that reached GitHub but was reported as failed; a tag on another commit fails the job.
5.  `publish` uploads the library built from the tag to the Central Portal, see [Publishing](#publishing). It runs in
    the GitHub environment `release`, which holds the publishing secrets and can require an approval.
6.  `github-release` creates the GitHub release `vX.Y.Z` of the tag, with the notes of that version from the changelog
    (`getChangelog`), so only a published version has one. The release is marked as the latest one only if it is final
    and has the highest version of all final tags, so releasing `1.0.1` after `1.1.0` leaves `1.1.0` the latest. An
    existing release is updated instead.

When `resolve`, `verify` or `release-commit` fails before the commit is made, nothing was created, so fix the cause and
start the workflow again. When a later job fails, fix the cause and use "Re-run failed jobs" of the run: only the
failed job and the ones after it are repeated, and the commits and the tag already made are left alone. The jobs after
the failed one do not run until then. Starting the workflow again does not help, as the release commit and the tag
already exist. If the branch moved after the run started, `release-commit` fails and re-running it fails again, so start
a new run. The exception is a branch that moved only because an earlier attempt of `release-commit` made its commit and
failed before saving the result: the repeated job finds the commit `Release X.Y.Z` on top of the checked out one and
reuses it.

Commits are created through GitHub API by `tools/ghcommit`, not by `git commit`, so that GitHub signs them and they
show up as verified; commits made by `git` on a runner are never signed. Tags created by `tools/tagrelease` are not
signed. Each commit is created only if its branch still points to the commit the job started from, so a branch pushed
to in the meantime is never overwritten and the job fails. Commits and tags pushed with `GITHUB_TOKEN` do not trigger
other workflows, so `ci.yml` does not run for them.

The token is limited to the jobs and steps that write: Gradle builds, which run the code of the build scripts and
plugins, never see it, and only `tag` keeps it in the git config, as it pushes. `publish` does not restore the Gradle
cache. Shell steps run with `-eo pipefail`.

## Publishing

`./gradlew publishToMavenLocal` installs the module to the local Maven repository.

Releases are uploaded to the Maven Central Portal by the [`nmcp`](https://github.com/GradleUp/nmcp) settings plugin,
configured in `settings.gradle.kts`:

```shell
./gradlew -Pversion=<version> -Psign nmcpPublishAggregationToCentralPortal
```

The task reads the Central Portal user token from `PUBLISHING_USERNAME` and `PUBLISHING_PASSWORD`, and the PGP key used
with `-Psign` from `SIGNING_KEY` and `SIGNING_PASSWORD`. The publishing type is `USER_MANAGED`, so the uploaded
deployment is published manually in the Central Portal.

The `publish` job of the release workflow runs this task with these four values as the secrets `PUBLISHING_USERNAME`,
`PUBLISHING_PASSWORD`, `SIGNING_KEY` and `SIGNING_PASSWORD` of the GitHub environment `release`, which has to be
created in the repository settings. Add required reviewers there to approve each upload.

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

# JSenML API

The SenML ([RFC 8428][rfc8428]) model of JSenML for Java 8+: immutable, framework-agnostic packs and records with
resolution and validation. It depends on JSpecify only and contains no serialization code.

> These pages live in the [`docs/`][docs-folder] folder of the repository and are published to the wiki on every push
> to `main`. Edit them there - changes made directly in the wiki are overwritten on the next publish.

## Contents

*   [Model](./Model) - packs, records, fields, builders and immutability.
*   [Extensions](./Extensions) - fields not defined by RFC 8428, including ones mandatory to understand.
*   [Resolution](./Resolution) - base fields, relative times, validation and violations.
*   [RFC Conformance](./RFC-Conformance) - where JSenML differs from RFC 8428.
*   [Development](./Development) - building, conventions, CI and these docs.

## At a glance

*   **Java:** 8+ (multi-release JAR), JPMS module `io.github.jsenml` on 9+, JSpecify nullness annotations
*   **Dependencies:** JSpecify
*   **License:** Apache 2.0

[rfc8428]: https://www.rfc-editor.org/rfc/rfc8428

[docs-folder]: https://github.com/jsenml/jsenml-api/tree/main/docs

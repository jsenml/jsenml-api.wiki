# Extensions

Fields not defined by RFC 8428 are kept as record extensions ([RFC 8428, Section 4.4][rfc-4-4]), an immutable, ordered
`SenmlExtensions` set returned by `SenmlRecord.getExtensions()`.

## Values and names

Values are scalars only:

*   `String`;
*   finite number, stored as `Double`;
*   `Boolean`;
*   octets (`DataValue`, see [Model](./Model#octets)).

Names follow the SenML label syntax `[A-Za-z0-9][-_:.A-Za-z0-9]*` and must not be a label registered by RFC 8428
(`n`, `v`, `bn`, ...). `SenmlExtensions.isValidName(name)` checks both; invalid names are rejected with
`IllegalArgumentException`.

Two naming conventions carry meaning:

*   names ending with `_` are **mandatory to understand** - a receiver that does not understand them must reject the
    pack, see below;
*   names starting with `b` are **base extensions** - like base fields, they apply to following records, as defined by
    the specification introducing them.

## Building and reading

Set extensions on the record builder, or build a set separately:

```java
SenmlRecord record =
    SenmlRecord.builder()
        .name("temp")
        .value(21.5)
        .extension("accuracy", 0.1)
        .extension("calibrated", true)
        .build();

SenmlExtensions extensions =
    SenmlExtensions.builder()
        .put("accuracy", 0.1)
        .put("raw", DataValue.wrap(new byte[] {1, 2, 3}))
        .build();
```

Read them by name and type:

*   `getString(name)`, `getNumber(name)`, `getBoolean(name)`, `getDataValue(name)` - the value, or `null` if absent; an
    extension of another type throws `IllegalStateException`;
*   `get(name)` - the value as `Object` (`String`, `Double`, `Boolean` or `DataValue`), when the type is not
    known up front;
*   `names()`, `contains(name)`, `size()`, `isEmpty()`.

`SenmlExtensions.empty()` is the shared empty set, `toBuilder()` derives a modified copy.

## Mandatory to understand

The model keeps mandatory extensions as any other, as it cannot know which ones the application understands.
`SenmlPack.resolve` checks them: every extension ending with `_` must be listed as accepted, otherwise it is reported
as a violation:

```java
SenmlPack resolved =
    pack.resolve(SenmlResolveOptions.builder().acceptExtension("accuracy_").build());
```

Accepting a name that does not end with `_` throws `IllegalArgumentException`. See [Resolution](./Resolution) for how
extensions are carried to resolved records.

[rfc-4-4]: https://www.rfc-editor.org/rfc/rfc8428#section-4.4

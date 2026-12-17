# Model

The model lives in `jsenml-api` (package `io.github.jsenml`) and has no serialization dependencies. All types are
immutable, thread-safe and `Serializable`; they are final classes created through builders and static factories.

## Pack

`SenmlPack` is an ordered list of records ([RFC 8428, Section 4][rfc-4]). It implements `Iterable<SenmlRecord>`.

Creating packs:

*   `SenmlPack.of(record, ...)` and `SenmlPack.of(collection)` - from records, in the given order;
*   `SenmlPack.of()` - the shared empty pack;
*   `SenmlPack.builder()` - `add(record)`, `addAll(records)`, `build()`;
*   `SenmlPack.collector()` - a `Collector` for streams, e.g.
    `pack.stream().filter(r -> "Cel".equals(r.getUnit())).collect(SenmlPack.collector())`.

Reading packs:

*   `getRecords()`, `get(index)`, `getFirst()`, `getLast()`, `size()`, `isEmpty()`, `stream()`;
*   `isResolved()` - whether the pack is already in resolved form;
*   `resolve()`, `resolve(options)` - the equivalent pack in resolved form, see [Resolution](./Resolution).
*   `sortedByTime()`, `sorted(keyExtractor)` - the pack with records sorted (stable), only for a pack in resolved form,
    see [Resolution](./Resolution#chronological-order).

## Record

`SenmlRecord` holds base fields, which apply to this record and all following records of the pack until overridden,
and regular fields, which apply to this record only. Every field is optional. Getters return `null` for absent fields:

*   **Base fields:**
    *   `getBaseName()` (`bn`) - prefix of names of this and following records;
    *   `getBaseTime()` (`bt`) - added to times;
    *   `getBaseUnit()` (`bu`) - default unit;
    *   `getBaseValue()` (`bv`) - added to numeric values;
    *   `getBaseSum()` (`bs`) - added to sums;
    *   `getBaseVersion()` (`bver`) - SenML version as a `Long`, 10 by default.
*   **Regular fields:**
    *   `getName()` (`n`), `getUnit()` (`u`);
    *   value fields: `getValue()` (`v`, number), `getStringValue()` (`vs`), `getBooleanValue()` (`vb`), `getDataValue()`
        (`vd`, octets as a `DataValue`);
    *   `getSum()` (`s`), `getTime()` (`t`), `getUpdateTime()` (`ut`).
*   **Extensions:** `getExtensions()` - fields not defined by RFC 8428, see [Extensions](./Extensions).

`hasBaseFields()` tells whether any of `bn`, `bt`, `bu`, `bv`, `bs` or `bver` is present.

Numeric fields are `Double` and must be finite. Records are not checked against cross-field rules (a single value
field, a name present) when built, so any pack received on the wire can be represented as-is; [resolving](./Resolution)
validates them.

## Builders

`SenmlRecord.builder()` creates a record, `record.toBuilder()` a modified copy:

```java
SenmlRecord record =
    SenmlRecord.builder()
        .name("temp")
        .unit("Cel")
        .value(21.5)
        .time(1_700_000_000)
        .extension("accuracy", 0.1)
        .build();

SenmlRecord warmer = record.toBuilder().value(22.0).build();
```

Builder rules:

*   Setters accept `null` to clear a field.
*   Numeric setters accept any `Number`, converted to `double`: `Float` through its decimal representation (`23.1f`
    becomes `23.1`), other types with `Number.doubleValue()`, so `long` values beyond ±2^53 or `BigDecimal` values may
    lose precision. Infinite and NaN values are rejected with `IllegalArgumentException`.
*   `dataValue(String)` takes base64url text (padding optional); `dataValue(DataValue)` takes octets,
    see [Octets](#octets).
*   `extension(name, value)`, `removeExtension(name)` and `extensions(SenmlExtensions)` manage extensions.
*   Builders are mutable and not thread-safe; built records are immutable.

## Equality and text

Packs, records and extensions implement `equals` and `hashCode` by value, so packs with the same content are equal. `toString()` lists present fields with their SenML labels, e.g.
`SenmlRecord[n=temp, u=Cel, v=21.5]`.

## Octets

`DataValue` holds the octets of a Data Value or of an octets extension. It is immutable as long as the array passed to
`DataValue.wrap(byte[])` is not modified afterwards, which does not copy it; `DataValue.copyOf(byte[])` copies, and
`DataValue.fromBase64(String)` decodes base64url text (padding optional).

`DataValue.empty()` is the shared empty value, which every factory returns for zero octets. `DataValue.readFrom(InputStream, int)`
reads an exact number of octets from a stream.

Octets are read with `size()`, `byteAt(int)`, `toByteArray()` (a copy), `copyTo(byte[], int)` and
`copyTo(byte[], int, int)` (the first octets), `writeTo(OutputStream)` and `asReadOnlyByteBuffer()`; `toBase64()` returns
unpadded base64url text, as in the text representations.

## Labels and number format

`SenmlTextFormat` holds the labels of the text representation (`SenmlTextFormat.BASE_NAME` is `"bn"`, ...), number
formatting (`formatNumber`), base64url formatting of octets (`formatBytes`) and `isMandatoryToUnderstand(label)`.

## Exceptions

All exceptions extend `SenmlException` (a `RuntimeException`):

*   `SenmlCodecException` - encoding or decoding a pack failed, e.g. malformed input;
*   `SenmlViolationException` - a pack breaks SenML rules, thrown by `resolve`, see [Resolution](./Resolution).

Invalid builder arguments throw `IllegalArgumentException`.

[rfc-4]: https://www.rfc-editor.org/rfc/rfc8428#section-4

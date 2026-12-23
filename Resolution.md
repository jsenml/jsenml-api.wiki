# Resolution

Received packs are usually compact: base fields shared by several records, relative times, a base value added to
values. `SenmlPack.resolve` returns the equivalent pack in resolved form ([RFC 8428, Section 4.6][rfc-4-6]), where
every record stands on its own, and validates every record on the way.

## Rules

In resolved form, base fields (except Base Version) are applied to and removed from each record:

*   base name is prepended to the name;
*   base unit fills a missing unit;
*   base value is added to the numeric value, and a record without any value field gets the base value as its value, as
    the RFC counts a missing value as zero (Section 4.5.4); a record with a string, boolean or data value gets no numeric
    value, as it would have two value fields;
*   base sum and sum are added together, a missing one counting as zero, so a record with base sum in effect but no sum
    of its own resolves to the base sum (RFC 8428, Section 4.5.4);
*   base time is added to the time;
*   relative times (below 2^28, about 8.5 years) are converted to absolute times relative to "now"
    ([RFC 8428, Section 4.5.3][rfc-4-5-3]); a record without time and base time is a measurement taken "now".

Additions are done in decimal and rounded to `double` once, so `0.1 + 0.2` resolves to `0.3`.

Base Version is not a value to apply: a non-default version (other than 10) is kept on every resolved record, the
default one is dropped. Like other base fields, a Base Version applies from its record on, until the next one.

`resolve` deliberately accepts any version, so that applications can build their own SenML-based models on it (e.g.
feature bits of [RFC 9100][rfc-9100]). RFC 8428, Section 4.4 requires a recipient not to use a pack of a version it
does not understand, and all records of a pack to have the same version - checking that is up to the application,
e.g. with `getBaseVersion()` of resolved records.

```java
SenmlPack pack =
    SenmlPack.of(
        SenmlRecord.builder()
            .baseName("urn:dev:ow:10e2073a01080063:")
            .baseTime(1.320067464e9)
            .baseUnit("%RH")
            .value(20)
            .build(),
        SenmlRecord.builder().unit("lon").value(24.30621).build(),
        SenmlRecord.builder().name("temp").unit("Cel").time(60).value(23.1).build());

SenmlPack resolved = pack.resolve();

// urn:dev:ow:10e2073a01080063:     %RH  t=1.320067464E9  v=20.0   (name is the base name alone)
// urn:dev:ow:10e2073a01080063:     lon  t=1.320067464E9  v=24.30621
// urn:dev:ow:10e2073a01080063:temp Cel  t=1.320067524E9  v=23.1
```

## Time and options

Relative times need "now", and mandatory extensions need to be accepted. Both are settings of
`SenmlResolveOptions`, which `resolve(options)` takes; `resolve()` uses the defaults - "now" is the moment of resolving and no
accepted extensions:

```java
SenmlPack resolved =
    pack.resolve(
        SenmlResolveOptions.builder()
            .now(receivedAt)                  // default: the moment of resolving
            .acceptExtension("accuracy_")     // or .acceptExtensions(names)
            .build());
```

`resolve(Instant now)` is a shortcut for the common case of setting only "now", e.g. `pack.resolve(receivedAt)`.
New settings are added to the options, not as more overloads of `resolve`.

## Validation

Every resolved record must have:

*   a valid name, matching `[A-Za-z0-9][A-Za-z0-9-:./_]*`;
*   at most one value field (`v`, `vs`, `vb`, `vd`);
*   a value field, unless it has a sum ([RFC 8428, Section 4.2][rfc-4-2]);
*   finite resolved numbers (adding base fields must not overflow);
*   no mandatory extensions (ending with `_`) other than the accepted ones, see [Extensions](./Extensions).

A record made only of base fields (e.g. `{"bn":"urn:dev:ow:10e2073a01080063:","bt":1.320067464e+09}`) has neither a
value nor a sum (and no Base Value to become one), so `resolve` rejects it with `no value field (v, vs, vb, vd) and no sum (s)`, even though the base fields would apply to the
records after it. [RFC 8428, Section 4.2][rfc-4-2] requires a value or a sum in every record, and Section 4.6 resolves
each record on its own without dropping any, so the RFC has no notion of a record that only carries base fields. Some
devices send such a record first; `resolve` does not accept it, and the base fields have to be moved into the first
record that has a value.

Validation does not stop at the first problem. `SenmlViolationException.getViolations()` lists all violations of all
records in pack order, each with `getRecordIndex()` and a human-readable `getReason()`:

```java
try {
    SenmlPack resolved = pack.resolve();
} catch (SenmlViolationException e) {
    for (SenmlViolation violation : e.getViolations()) {
        log.warn("record {}: {}", violation.getRecordIndex(), violation.getReason());
    }
}
```

The exception message is derived from the violations and is not meant to be parsed.

## Chronological order

Resolved form also needs records in chronological order ([RFC 8428, Section 4.6][rfc-4-6]). `resolve` keeps the order
of the received pack, so sort the resolved pack when the order matters:

```java
SenmlPack chronological = pack.resolve().sortedByTime();
```

`sortedByTime()` is a shortcut of `sorted(SenmlRecord::getTime)`; `sorted` takes any key, records with a `null` key
come first. Both are stable: records with equal keys keep their order. Sorting is only allowed on a pack in resolved
form and throws `IllegalStateException` otherwise, as base fields apply to the records following them and reordering
would change their meaning. In resolved form every record has an absolute time, as a missing one resolves to "now".

## Extensions in resolved records

Regular extensions are kept on each resolved record. Base extensions (names starting with `b`) are not carried over:
resolved records have no base fields, and how a base extension resolves is defined by the specification introducing
it. Accepted mandatory base extensions are left to the caller, who reads them from the original pack.

## Resolved form

`isResolved()` tells whether a pack is already in resolved form: no record has base fields or base extensions, every
record has an absolute time, and a non-default Base Version is present in every record. Resolving such a pack returns it
as is. Resolved form does not imply validity - only `resolve` validates records - nor chronological order, see
[Chronological order](#chronological-order).

[rfc-4-2]: https://www.rfc-editor.org/rfc/rfc8428#section-4.2

[rfc-4-5-3]: https://www.rfc-editor.org/rfc/rfc8428#section-4.5.3

[rfc-4-6]: https://www.rfc-editor.org/rfc/rfc8428#section-4.6

[rfc-9100]: https://www.rfc-editor.org/rfc/rfc9100

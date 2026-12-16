# 3. Base Value becomes the value of a record without one

- Status: accepted
- Date: 2026-12-14

## Context

[RFC 8428, Section 4.5.4][rfc-4-5-4] counts a missing Base Value or Value as zero and adds them to get the value of the
measurement. Section 4.2 requires exactly one value field, or none when there is a sum.

An earlier version applied the Base Value only to records with `v`, so that a record with `vs`, `vb` or `vd` would not
get a second value field. As a result a record with a Base Value in effect and no value field was reported as having
neither value nor sum, although the RFC gives it the Base Value as its value.

## Decision

`resolve` gives the Base Value as `v` to a record without any value field (`v`, `vs`, `vb`, `vd`), including a record
that only has a sum. A record with `vs`, `vb` or `vd` does not get it: the RFC would give it two value fields, which
Section 4.2 forbids, so it is the one place where `resolve` does not follow Section 4.5.4.

The behavior had to be settled before 1.0, as changing what `resolve` returns for a given pack is a change of behavior
that a binary compatibility check does not catch.

## Consequences

- A pack that relies on a Base Value with sum-only records resolves as the RFC describes, instead of being rejected.
- A record with a sum and no value gains a `v` when a Base Value is in effect. Applications that treat `v` as "this is
  a gauge" and `s` as "this is a counter" must not apply a Base Value to counters.
- The remaining deviation is listed in [RFC Conformance](https://github.com/jsenml/jsenml-api/blob/main/docs/RFC-Conformance.md).

[rfc-4-5-4]: https://www.rfc-editor.org/rfc/rfc8428#section-4.5.4

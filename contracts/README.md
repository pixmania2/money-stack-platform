# contracts

The public contracts of the Money Stack services. **This folder is the source of truth** (Bahi design Q3):
a service vendors a pinned copy and checks in CI that its copy matches the pinned version. A service never
edits its vendored copy.

```
contracts/
  bahi/v1/
    openapi.yaml                 HTTP API, OpenAPI 3.1
    events/
      envelope.schema.json       CloudEvents 1.0 envelope as Bahi emits it (structured JSON mode)
      defs.schema.json           shared definitions
      ledger.entry.posted.v1.schema.json
      ledger.entry.pending.v1.schema.json
      ledger.entry.voided.v1.schema.json
      ledger.period.closed.v1.schema.json
    examples/                    valid sample payloads, checked in CI
  CHANGELOG.md
```

## Conventions every contract follows

- **Money**: integer minor units as **base-10 integer strings** (`"1180000"`), within the signed 64-bit
  range, plus an asset code whose `scale` places the decimal point. Never JSON numbers, never floats.
- **Business dates** are `YYYY-MM-DD` in the Asia/Kolkata calendar and always supplied by the caller.
  Timestamps are RFC 3339 UTC.
- **Ids** are UUIDv7 strings. Nothing may derive ordering from an id.
- **Errors** are RFC 9457 problem+json with `type` = `urn:<service>:problem:<slug>`.
- **Events** are CloudEvents 1.0, structured JSON mode. `dataschema` = `urn:<service>:schema:<type>`.
  Delivery is at-least-once; consumers dedupe on `id`.
- **Tenancy** comes from credentials, never from a path, body or client-set header. Events carry `tenantid`.

## Versioning

- HTTP: the major version is in the path (`/v1`). `info.version` is semver for the document itself.
- Events: the major version is in the type (`ledger.entry.posted.v1`) and in the topic (`ledger.entries.v1`).
- A contract version is a git tag on this repository: `bahi-contracts/v1.0.0`. Services pin a tag.
- While `info.version` carries `-draft`, anything may change. Drafts are not vendored by a merged service.

## What is a breaking change

Breaking changes need a new major version (`/v2`, `*.v2`), running side by side with the old one until no
consumer is left. Within a major version, **only additive changes** are allowed.

| Change | Breaking? |
|--------|-----------|
| Add an optional request field, a response field, an endpoint, an event type | No |
| Add a new problem `type` (clients must treat unknown types by HTTP status) | No |
| Add a value to a **response** enum (`status`, `kind`) | No, *if* the field's description says new values may appear. Otherwise yes |
| Add a value to a **request** enum | No |
| Add a required request field, or make an optional one required | **Yes** |
| Remove or rename anything (field, endpoint, enum value, problem type, event type) | **Yes** |
| Change a type, format, pattern or unit (e.g. string amounts to numbers, minor to major units) | **Yes** |
| Tighten validation (shorter max length, smaller batch cap, narrower pattern) | **Yes** |
| Loosen validation (longer max length, larger batch cap) | No |
| Change the meaning of a field without changing its shape (e.g. `time` from commit time to publish time) | **Yes** |
| Change status-code semantics (e.g. 409 to 422 for a case) | **Yes** |
| Change the event partition key or the ordering guarantee | **Yes** |
| Change `title` of a problem type; change `detail` text | `title`: yes. `detail`: no (clients must not parse it) |

Consumers must, in turn, **ignore unknown fields** in responses and event data. That is what makes
additive changes safe.

## CI checks (to be added with the first service that vendors a contract)

1. `openapi.yaml` validates as OpenAPI 3.1; every event schema validates against JSON Schema 2020-12.
2. Every file in `examples/` validates against its schema.
3. A breaking-change diff against the last tag (e.g. `oasdiff breaking`) fails the build unless the
   major version changed.

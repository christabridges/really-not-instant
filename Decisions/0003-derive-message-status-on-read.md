# 3. Derive message status on read, with a path to scheduled transitions

Date: 2026-12-02

## Status

Proposed

## Context

`MessageStatusStrings` defines `Sent`, `InTransit`, `WaitingForDelivery`, `Delivered`, `Read`, and
`Failed`. Currently only `Sent` is written (`SendMessageEndpoint`); the remaining transitions have
not been implemented yet.

When status progression is implemented, message status will need to change over time. Clients
should eventually receive server-authoritative status updates, rather than computing status
themselves. Hosting is Render's free tier, so an always-on worker is not free. Status is stored as a
string column with an index, and `IPersistence<T>` currently supports only `Read(Guid)` and `Save`,
so there is no query surface for time-based status selection.

## Decision

- Derive time-based in-flight status on read from persisted timestamps such as `SentAtUtc` and
  `PlannedDeliveryTimeUtc`, rather than requiring a background worker to advance rows through every
  time-based phase.
- Treat only transitions that cannot be derived from timestamps as persisted state: `Read`,
  `Failed`, and any future exception or delay events.
- Keep the status calculation in one server-side component, exposed through the existing status
  endpoint and reused by the future inbox endpoint.
- Define the exact in-flight phases and their boundaries before implementing them. The current model
  only has `SentAtUtc` and `PlannedDeliveryTimeUtc`; `WaitingForDelivery` may also depend on
  recipient presence or availability, which is a separate decision.
- Defer a background scheduler or hosted service until live push (Step 7) or failure-timeout
  processing makes it necessary.
- Add an index on `PlannedDeliveryTimeUtc`, and revisit the persistence/query surface, when
  time-based status queries need it.

## Consequences

- No worker is required for simple time-based status progression, so the free-tier deployment stays
  simple.
- The persisted `Status` column can disagree with a derived in-flight status. Persisted
  non-derivable statuses should take precedence, or the column should stop being treated as the
  source of truth for derivable phases.
- Querying messages by a derived in-flight phase becomes a time-range query rather than an equality
  query on `Status`.
- The same calculation must serve polling and, later, push. A scheduler can be added behind the
  service without changing the API.
- Until in-flight phase boundaries are defined, this ADR does not by itself specify when a message
  becomes `InTransit`, `WaitingForDelivery`, or `Delivered`.

## Alternatives considered

- **Background hosted service that updates rows.** Natural for push and timeouts, but requires an
  always-on process and makes status eventually consistent.
- **Event queue or scheduled jobs.** More robust at scale, disproportionate for the current
  deployment.
- **Persist every transition eagerly in the request path.** Simple reads, but writes on read and no
  benefit until push exists.

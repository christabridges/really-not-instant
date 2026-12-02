# 2. Compute delivery time once at send time

Date: 2026-12-02

## Status

Accepted

## Context

The product premise is that messages travel at walking pace. A message's arrival time is the send
time plus the walking duration between two fixed locations.

`SendMessageEndpoint` asks `DeliveryTimeCalculator`, which asks the OpenRouteService foot-walking
matrix for a duration in seconds. The result is stored as
`PlannedDeliveryTimeUtc = SentAtUtc + duration`.

The roadmap includes progress and ETA (Step 6), live updates (Step 7), and multiple couriers,
weather, and random delays (Step 9). Recalculating continuously would let the ETA change, but it
adds provider cost and latency, and creates a second source of truth for arrival.

## Decision

- Compute the route duration exactly once, during the send request.
- Persist the result as an absolute UTC timestamp in `Messages.PlannedDeliveryTimeUtc` and treat
  that as the message's arrival contract.
- Do not store route geometry, and do not recalculate the duration as time passes.
- Anything that displays progress derives it from `SentAtUtc`, `PlannedDeliveryTimeUtc`, and the
  current time.

## Consequences

- Sending depends synchronously on a third-party API, so a provider outage can block sends
  (see [ADR-0006](0006-fail-send-when-delivery-time-unavailable.md)).
- Progress and ETA are simple arithmetic and need no background job.
- A frozen timestamp cannot react to weather, delays, or a change of courier. Step 9 will require
  new persisted state and will probably supersede this ADR.
- Position along the route is not derivable from a duration alone. Step 6 must either store route
  geometry or show progress as a percentage/ETA only.
- `PlannedDeliveryTimeUtc` is nullable because the calculation can fail; the status model needs a
  deliberate answer for that case (see ADR-0006).

## Alternatives considered

- **Recalculate continuously.** Allows dynamic delays, but repeatedly pays for provider calls and
  makes the ETA a moving target.
- **Store the full route and interpolate position.** Richer waiting UI, but needs new schema and a
  directions request rather than a matrix request.

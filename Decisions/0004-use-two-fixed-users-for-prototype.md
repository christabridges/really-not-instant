# 4. Use two fixed users for the prototype

Date: 2026-12-02

## Status

Accepted

## Context

`SendMessageEndpoint` constructs Rose Tyler and Donna Noble inline on every request, with
coordinates for Land's End and John O'Groats.

`User.Id` is initialised with `Guid.NewGuid()` per instance, so the same person receives a
different ID on every send. `Messages.SenderId` and `Messages.RecipientId` are bare GUIDs with no
foreign keys, and there is no `Users` table.

There is no authentication or authorisation. Anyone can call the send endpoint, and message status
is readable by message GUID. Message content is stored in plaintext.

The roadmap wants configurable users, real accounts, and user-entered or geolocated addresses.

## Decision

- For now the cast is fixed: the sender is always Rose and the recipient is always Donna. Users and
  locations are not persisted and are not authenticated.
- Do not add an ad-hoc user model just to support the current screens.
- Before the recipient inbox, configurable users, or any multi-user deployment, introduce persisted
  `Users` and `Locations`, stable IDs, foreign keys from `Messages`, and an authentication and
  authorisation decision. That work should supersede this ADR.
- Treat message contents as visible to anyone holding the message ID until an access-control
  decision is made.

## Consequences

- The prototype stays small and avoids building identity prematurely.
- Sender and recipient IDs are not stable, so messages cannot be grouped by user in the current
  schema. Any inbox work must fix this first.
- No privacy guarantee exists for message content.
- Tests and demos have predictable data, at the cost of not exercising real user flows.
- The hardcoded names and coordinates are a deliberate fixture, not an unfinished feature. This ADR
  explains why they live in the endpoint.

## Alternatives considered

- **Add a `Users` table now.** Necessary eventually, but adds identity and authentication scope
  before the delivery model is settled.
- **Pass user IDs from the frontend.** With no authentication this would be trivially spoofable.

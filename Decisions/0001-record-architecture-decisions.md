# 1. Record architecture decisions

Date: 2026-12-02

## Status

Accepted

## Context

Really Not Instant is a learning project. Its architectural choices currently live in the README,
the commit history, and the heads of the people working on it. No
format or process has been chosen for how to record decisions alongside the code.

Some choices are easy to misread later. For example, `DistanceApiService` calls OpenRouteService by
hand because there is no SDK and the service is free, not because the HTTP plumbing was left
unfinished. Without recorded context, a future contributor may "fix" a deliberate decision.

## Decision

We will record architecturally significant decisions as Architecture Decision Records (ADRs) in
`Decisions/`, using Michael Nygard's format: Title, Date, Status, Context, Decision, Consequences.

- Files are numbered sequentially (`0001-...`, `0002-...`) and named after the decision.
- ADRs are immutable once accepted. If a decision changes, write a new ADR that supersedes the old
  one, and set the old one's status to `Superseded by ADR-NNNN`.
- Status is one of `Proposed`, `Accepted`, `Deprecated`, or `Superseded`.
- "Architecturally significant" means a decision that is expensive to reverse, affects multiple
  parts of the system, or would surprise a future reader.

## Consequences

- Decisions and their rationale become discoverable without reading git history.
- Writing an ADR adds a small amount of overhead to significant changes.
- Proposed ADRs are intentionally incomplete until accepted or rejected; they are not a substitute
  for design discussion.
- The README remains the high-level description; ADRs capture the "why" behind specific choices.

---
title: Synaptik Event Observability
type: adr
status: accepted
date: 2026-12-10
tags:
  - observability
  - component-design
---

# Synaptik Event Observability

## Context

Synaptik components perform common event-related operations across different
implementations and specializations.

Inconsistent notification contracts for semantically equivalent operations
make it difficult to observe components generically and introduce unnecessary
coupling between consumers and component implementations.

## Decision

This decision extends
[Component Event Emission](0003-component-event-emission.md) by establishing
requirements for observing operations involving Synaptik events.

Synaptik must define canonical notification contracts for common event
operations.

Components must:

- Reuse canonical notification contracts for semantically equivalent operations.
- Emit notifications only for operations relevant to their defined responsibilities.
- Emit notifications at the point where the represented activity or outcome occurs.
- Respect established execution and failure propagation boundaries.

Acceptance for deferred delivery must not be represented as successful
event delivery. Delivery notifications must represent actual delivery
outcomes independently of when the invoking operation completes.

Component specializations may extend canonical notification contracts with
additional notifications representing their specialized responsibilities.

Transport-specific notifications must not replace applicable Synaptik event
notifications.

The code defines the authoritative notification names, payload types, and
emission conditions.

## Rationale

Canonical notification contracts allow consumers to observe semantically
equivalent operations across different component implementations without
requiring implementation-specific knowledge.

Separating Synaptik event notifications from specialized notifications
preserves a consistent observation model while allowing components to expose
additional operational information.

## Consequences

- Consumers can observe common event operations independently of component
  implementations.
- New components must reuse applicable notification contracts rather than
  introduce equivalent alternatives.
- Specialized notifications remain independently extensible.
- Notification contracts can evolve without duplicating their definitions in
  decision records.

## Implementation guidance

Notifications such as `event:received` and `event:processed` should have
consistent meanings wherever they are applicable.

A Transport Gateway receiving a transport message and subsequently
constructing a Synaptik event represents two distinct observable operations.

A component must not report successful event processing based solely on
successful receipt of a transport message.

A batching Transport Channel may emit a notification such as `event:queued`
when an event is accepted into a pending batch. A notification such as
`event:delivered` represents successful delivery according to the configured
delivery semantics, not acceptance into the batch.

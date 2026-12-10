# Synaptik Decisions

This directory contains Synaptik's architectural decision records (ADRs) and
engineering decision records (EDRs).

These records extend the decisions in
[sektek/engineering](https://github.com/sektek/engineering).

## Scope and authority

See [0000 — Scope and Authority](0000-scope-and-authority.md) for the
applicability of engineering decisions, precedence, and record conventions.

## Decisions

- [0001](0001-event-handler-abstraction.md): define the EventHandler
  abstraction and the handling semantics of Endpoints, Channels, and
  Processors.
- [0002](0002-event-handler-failure-propagation.md): define failure propagation
  and explicit error handling.
- [0003](0003-component-event-emission.md): define component-level observation
  through Node.js-compatible event emission.
- [0004](0004-channel-abstraction.md): define Channel responsibilities,
  composition, destinations, and execution semantics.
- [0005](0005-execution-strategies-for-event-propagation.md): require
  configurable Utility Belt execution strategies for multi-event propagation.
- [0006](0006-transport-channel-abstraction.md): define Transport Channel
  responsibilities, logical flow boundaries, and delivery guarantees.
- [0007](0007-gateway-abstraction.md): define Gateway responsibilities,
  construction, execution boundaries, and lifecycle separation.
- [0008](0008-transport-gateway-abstraction.md): define Transport Gateway
  responsibilities, flow boundaries, and receipt semantics.
- [0009](0009-transport-serialization-and-transformation.md): require
  independently configurable transport serialization and transformation.
- [0010](0010-transport-component-lifecycle.md): define transport lifecycle
  requirements, resource ownership, and shutdown responsibilities.
- [0011](0011-synaptik-event-observability.md): define canonical event
  notification contracts and their reuse and specialization.
- [0012](0012-transport-operation-observability.md): define transport-specific
  notification contracts and their relationship to Synaptik event notifications.
- [0013](0013-transport-delivery-and-receipt-semantics.md): preserve native
  transport semantics and distinguish deferred acceptance from delivery.

## Propose a decision

1. Assign the next available number in the shared ADR and EDR sequence.
2. Create a Markdown file following the conventions in
   [Scope and Authority](0000-scope-and-authority.md).
3. Add the record to the Decisions section of this README.
4. Open a pull request for review.

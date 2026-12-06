---
title: Channel Abstraction
type: adr
status: proposed
date: 2026-12-06
tags:
  - event-handling
  - channels
  - component-design
---

# Channel Abstraction

## Context

[EventHandler Abstraction](0001-event-handler-abstraction.md) establishes a
Channel as an event handling component that assumes responsibility for onward
event propagation.

Channels provide the compositional building blocks through which Synaptik
constructs event processing flows. Individual Channels may perform substantially
different operations while fulfilling the same fundamental architectural role.

Establishing common Channel requirements provides a foundation for designing
Channel implementations and specializations.

## Decision

A Channel assumes responsibility for onward event propagation according to
its defined behavior.

### Responsibilities

A Channel must:

- Accept an event through its `send` operation.
- Perform its defined responsibility in response to the event.
- Manage onward event propagation according to its defined behavior.
- Remain composable with other event handling components.

A Channel may propagate zero, one, or multiple events in response to a
received event.

Propagated events may be the original event or events derived from it.

### Composition

Channels should encapsulate focused responsibilities and delegate unrelated
behavior to other components.

Channels must not require knowledge of their position within a flow or the
broader purpose of that flow.

Independently variable behaviors should be independently replaceable, with
sensible defaults provided wherever possible, in accordance with SEKTEK
engineering decisions.

### Destinations

A Channel may propagate events to local EventHandlers or external destinations.

A Channel must not require knowledge of a destination's internal implementation
beyond the contract necessary to fulfill its responsibility.

The mechanism through which an event is propagated is determined by the
Channel's defined behavior.

### Execution semantics

Successful completion of the `send` operation indicates that the Channel has
fulfilled its defined responsibility for the received event.

Successful completion does not inherently guarantee:

- That an event was propagated.
- That downstream event processing has completed.
- That an event has been durably persisted.
- That an external consumer has received or processed an event.

Additional guarantees must be established by the Channel's documented contract.

Channels follow [EventHandler Failure Propagation](0002-event-handler-failure-propagation.md).
A Channel whose defined responsibility includes handling or suppressing
downstream failures may complete successfully despite such a failure.

Channels exposing observable activities and outcomes follow
[Component Event Emission](0003-component-event-emission.md).

### Specialization

Channel specializations may establish additional responsibilities, requirements,
and execution guarantees.

A Transport Channel, for example, specializes the Channel abstraction by
propagating events across a transport boundary.

Such specializations must preserve the fundamental Channel semantics
established by the EventHandler abstraction.

## Rationale

Separating event propagation from individual processing responsibilities
allows event handling behavior to be assembled through composition.

A minimal Channel abstraction accommodates different propagation mechanisms
without imposing requirements specific to particular implementations or
transports.

Explicit execution semantics prevent consumers from assuming guarantees that
a Channel does not provide.

## Consequences

### Positive

- Channels remain reusable across different event processing flows.
- Event propagation responsibilities remain explicit.
- Complex behavior can be assembled through composition.
- Specialized Channels can establish additional guarantees without expanding
  the common Channel contract.

### Negative

- The Channel contract alone does not communicate all execution or delivery
  guarantees.
- Consumers must understand the defined behavior of the Channels they use.
- Specialized requirements must be established separately.

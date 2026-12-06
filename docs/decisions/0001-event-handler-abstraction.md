---
title: EventHandler Abstraction
type: adr
status: accepted
date: 2026-12-06
tags:
  - event-handling
  - component-design
---

# EventHandler Abstraction

## Context

Synaptik provides a compositional architecture for event-driven systems.
Components participating in this architecture accept events and perform
operations in response to them.

Although these components share the responsibility of handling events, they
differ in their responsibility for event propagation and the return of
resulting events.

Establishing distinct event handling abstractions provides a consistent
architectural vocabulary and establishes expectations for component design
and composition.

## Decision

An EventHandler is a component that accepts an event and performs a defined
operation in response to that event.

Synaptik defines three fundamental event handling abstractions: Endpoint,
Channel, and Processor.

### Endpoint

An Endpoint accepts an event through its `handle` operation and performs a
defined responsibility without onward event propagation.

An Endpoint does not return a resulting event to the caller.

### Channel

A Channel accepts an event through its `send` operation and assumes
responsibility for onward event propagation according to its defined behavior.

A Channel is not required to propagate every event it receives. Its defined
behavior may include conditional propagation, transformation, routing,
distribution, or discarding of events.

A Channel does not return a resulting event to the caller.

### Processor

A Processor accepts an event through its `process` operation, performs a
defined operation, and returns a resulting event to the caller.

Responsibility for onward propagation of the resulting event remains with
the caller.

Processors may be used independently, composed with other components, or used
in request-reply interactions.

### Flow boundaries

The architectural role of an EventHandler is distinct from its position within
an event processing flow.

The termination of a flow does not necessarily imply the termination of event
propagation.

A Channel may serve as a terminal component within a flow by transferring
responsibility for further event processing across a boundary. A Transport
Channel, for example, terminates the producing flow while transferring
responsibility for further event processing to the consumer.

This does not change its architectural role from a Channel to an Endpoint.

### Composition and specialization

EventHandlers should remain focused on their defined responsibilities and
should not require knowledge of the broader flows in which they participate.

Components may compose EventHandlers of different types to provide more
complex behavior.

Specializations may establish additional responsibilities, requirements, and
guarantees without altering the fundamental semantics of their respective
abstractions.

Architectural relationships do not require corresponding interface or class
inheritance relationships.

## Rationale

Distinguishing EventHandlers by their event propagation and return semantics
establishes clear boundaries of responsibility between components and their
callers.

Separating component roles from flow boundaries allows the same architectural
vocabulary to be applied consistently across local, distributed, and
request-reply event processing.

These distinctions enable composition without requiring a single abstraction
to accommodate incompatible handling semantics.

## Consequences

### Positive

- Event handling components have clearly defined architectural roles.
- Responsibility for onward event propagation is explicit.
- Components can be composed without ambiguity regarding their handling
  semantics.
- Specialized EventHandlers can establish additional requirements without
  expanding the fundamental abstractions.
- Local and distributed event processing can share a consistent architectural
  vocabulary.

### Negative

- Components must be designed with an explicit understanding of their event
  handling role.
- Adapters may be required when composing components with different handling
  semantics.
- Component roles alone do not establish delivery, durability, or execution
  guarantees.

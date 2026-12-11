---
title: Transport Gateway Abstraction
type: adr
status: accepted
date: 2026-12-06
tags:
  - gateways
  - transports
  - event-propagation
---

# Transport Gateway Abstraction

## Context

Gateways may receive events or messages across logical flow boundaries.
Transport sources differ in their representation, receipt mechanisms, and
delivery guarantees.

## Decision

A Transport Gateway is a specialization of the Gateway abstraction responsible
for receiving events or messages from a source outside the current flow and
introducing them into a Synaptik flow.

Transport Gateways must adhere to the
[Gateway abstraction](0007-gateway-abstraction.md),
[failure propagation](0002-event-handler-failure-propagation.md),
[component event emission](0003-component-event-emission.md), and
[execution strategy](0005-execution-strategies-for-event-propagation.md)
contracts.

### Transport responsibilities

- Receive messages according to the supported transport semantics.
- Translate received messages into Synaptik events when required.
- Allow independently variable behaviors, such as deserialization,
  transformation, acknowledgement, rejection, and recovery policies, to be independently configured
  where applicable.
- Provide sensible defaults wherever possible.
- Expose observable transport operations through component event emission.

A Transport Gateway does not inherently require a network, process,
serialization, asynchronous execution, or durable storage boundary.

### Flow boundaries

A Transport Gateway initiates a new flow. It must not assume that the
originating producer is another Synaptik component.

Transport-specific representations and receipt mechanisms must not impose
unnecessary requirements on downstream EventHandlers.

### Completion semantics

A Transport Gateway is responsible for coordinating the outcome of event
propagation with the receipt semantics of the transport.

Where the transport supports acknowledgement, rejection, or redelivery,
the Gateway must define and document how successful and failed event
propagation affect those operations.

Transport Gateways must allow consumers to utilize the native retry and
redelivery capabilities of the underlying transport where available.

Additional retry and recovery mechanisms may be provided independently of
native transport capabilities. These mechanisms must not prevent consumers
from utilizing native transport capabilities.

The outcome of event processing must remain distinct from the outcome of
associated transport operations.

## Rationale

Separating transport receipt from downstream propagation allows flows to
consume events from different sources without coupling their handlers to
transport-specific mechanisms.

Assigning ownership of receipt semantics to the Gateway makes delivery
behavior explicit without imposing a single acknowledgement policy.

## Consequences

- In-memory and external transports share a common Gateway abstraction.
- Downstream handlers need not manage transport receipt mechanisms.
- Consumers must understand the documented receipt and completion semantics
  of the selected Transport Gateway.
- Independently variable transport behaviors remain configurable.

## Alternatives considered

Requiring acknowledgement only after successful propagation would impose
a single receipt policy on transports and consumers with differing delivery
requirements.

## Implementation guidance

Acknowledgement upon receipt and acknowledgement after successful propagation
are both permissible where supported by the transport, provided their
behavior is intentional and documented.

A Gateway processing jobs may propagate failures to the underlying job
execution mechanism, allowing that mechanism to manage retries.

An HTTP Gateway may delegate response generation and failure handling to
independently configurable components or the underlying HTTP framework.

Specific acknowledgement policies, serialization and transformation
requirements, and detailed lifecycle requirements are outside the scope
of this decision.

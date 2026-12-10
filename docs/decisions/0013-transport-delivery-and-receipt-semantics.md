---
title: Transport Delivery and Receipt Semantics
type: adr
status: accepted
date: 2026-12-10
tags:
  - transport
  - delivery
  - failure-handling
---

# Transport Delivery and Receipt Semantics

## Context

Transports provide different mechanisms for delivering events, acknowledging
receipt, communicating processing outcomes, and recovering from failures.

Imposing uniform delivery and receipt semantics across transports would
prevent components from taking advantage of native transport capabilities
and could introduce misleading guarantees.

## Decision

This decision extends
[Transport Channel Abstraction](0006-transport-channel-abstraction.md) and
[Transport Gateway Abstraction](0008-transport-gateway-abstraction.md) by
establishing requirements for coordinating event processing with native
transport semantics.

Transport components must preserve the delivery and receipt semantics of
the underlying transport.

Transport Channels must:

- Define what successful completion of a delivery operation represents.
- Expose configurable delivery policies where supported by the transport.
- Not imply guarantees beyond those provided by the configured delivery mechanism.

Transport Gateways must:

- Coordinate event processing outcomes with applicable transport receipt and
  completion mechanisms.
- Expose configurable acknowledgement, rejection, and recovery policies where
  supported by the transport.
- Preserve the distinction between event processing outcomes and transport
  operation outcomes.

Transport components should leverage native transport retry and redelivery
capabilities rather than independently reimplementing equivalent behavior.

Delivery and receipt policies must be independently configurable where
applicable and provide sensible defaults.

Transport-specific delivery and receipt mechanisms must not introduce
additional requirements into the core EventHandler abstractions.

### Deferred delivery

Acceptance of an event for deferred delivery must be distinguished from
successful delivery of that event.

Where delivery is deferred, Transport Channels must define whether completion
of the invocation represents acceptance for delivery or completion of delivery.

Delivery notifications must represent actual delivery outcomes independently
of when the invoking operation completes, consistent with
[Synaptik Event Observability](0011-synaptik-event-observability.md) and
[Transport Operation Observability](0012-transport-operation-observability.md).

## Rationale

Preserving native transport semantics allows components to take advantage of
transport capabilities without introducing unnecessary abstractions or
coupling event processing logic to transport-specific concerns.

Independent configuration allows consumers to select delivery and recovery
policies appropriate to their application requirements.

## Consequences

- Delivery and receipt guarantees may differ between transport implementations.
- Event processing logic remains independent of transport acknowledgement and
  recovery mechanisms.
- Transport components must document their completion semantics and configurable
  policies.
- Successful event processing does not necessarily imply successful completion
  of the associated transport operation.
- Acceptance for deferred delivery does not imply successful delivery.

## Implementation guidance

### Transport Channels

A Transport Channel publishing messages to a broker may complete its delivery
operation when the message has been accepted for publication or when
publication has been confirmed by the broker, depending on the configured
delivery mechanism.

A Transport Channel submitting jobs to a queue may complete its delivery
operation when the queue accepts the job, independently of its subsequent
execution.

Where a transport supports both blocking and non-blocking delivery, consumers
should be able to configure the desired behavior.

A Transport Channel must not report successful delivery when the configured
delivery mechanism has failed. Failures occurring after the delivery operation
has completed must be communicated according to the component's defined
failure notification contract.

A batching Transport Channel may emit a notification such as `event:queued`
when an event is accepted into a pending batch. A delivery notification such
as `event:delivered` represents the successful delivery of that event, not
its acceptance into the batch.

With blocking delivery, the invocation remains pending until the event's
delivery outcome is known, allowing delivery failures to propagate to the
caller. With non-blocking delivery, the invocation may complete upon
acceptance for deferred delivery, with subsequent delivery outcomes
communicated through component notifications.

Batching and blocking delivery are independently variable behaviors.
Blocking delivery does not imply waiting for downstream event processing.

### Transport Gateways

A Transport Gateway consuming messages from a broker may acknowledge or
reject messages based on the outcome of event processing.

A Transport Gateway processing jobs may communicate failures to the underlying
job execution mechanism, allowing that mechanism to manage retries.

An HTTP Transport Gateway may delegate response generation and failure
handling to independently configurable components or the underlying HTTP
framework.

A failure to complete a transport operation following successful event
processing must not retroactively represent that event processing as
unsuccessful.

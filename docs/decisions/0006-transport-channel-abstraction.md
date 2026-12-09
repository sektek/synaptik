---
title: Transport Channel Abstraction
type: adr
status: accepted
date: 2026-12-06
tags:
  - channels
  - transports
  - event-propagation
---

# Transport Channel Abstraction

## Context

Channels may transfer events across logical flow boundaries through in-memory
collections, stores, or external transport systems. These destinations differ
in their representation, delivery, and durability guarantees.

## Decision

A Transport Channel is a specialization of the Channel abstraction responsible
for transferring events to a destination outside the current flow.

Transport Channels must adhere to the
[Channel abstraction](0004-channel-abstraction.md),
[EventHandler failure propagation](0002-event-handler-failure-propagation.md),
and [component event emission](0003-component-event-emission.md) contracts.

### Transport responsibilities

- Transfer events to the destination according to the supported delivery
  semantics.
- Translate events into destination-compatible representations when required.
- Allow independently variable behaviors, such as serialization,
  transformation, destination resolution, and delivery policies, to be
  independently configured where applicable.
- Provide sensible defaults wherever possible.
- Expose observable transport operations through component event emission.

A transport boundary is a logical flow boundary. It does not inherently
require a network, process, serialization, asynchronous execution, or
durable storage boundary.

### Flow boundaries

A Transport Channel terminates the local flow. Responsibility for subsequent
event propagation belongs to the consumer on the receiving side of the
transport, if one exists.

A Transport Channel must not assume that the receiving consumer is another
Synaptik component. Local continuation alongside transport delivery belongs
to the composition of Channels rather than the Transport Channel itself.

### Completion semantics

Successful completion of `send` must reflect the configured delivery semantics
of the Transport Channel. It does not inherently guarantee durable storage,
receipt by a consumer, or successful processing by a consumer.

Each Transport Channel must document its delivery and completion guarantees.

## Rationale

Separating logical flow boundaries from infrastructure boundaries allows
in-memory, persistent, and network-based transports to share a common
abstraction without imposing guarantees or mechanisms they do not require.

Independent customization allows consumers to adapt transport behavior
without replacing unrelated functionality.

## Consequences

- Transport Channels share a common role regardless of destination technology.
- Consumers can compose flows without assuming transport durability.
- Transport-specific guarantees must be understood when composing flows.
- Local continuation requires explicit composition.

## Alternatives considered

Restricting Transport Channels to external systems would exclude in-memory
destinations despite their equivalent role in transferring events outside
the current flow.

Allowing Transport Channels to own local continuation would combine transport
delivery with a separate propagation responsibility.

## Implementation guidance

A CollectorChannel may transfer an event to an in-memory collection, while a
StoreChannel may transfer it to a store. Neither role inherently requires
durability or serialization.

A potential in-memory queue transport can be composed using a CollectorChannel,
Utility Belt's Queue, and a ProviderGateway. The queue forms the logical
boundary between the producing and consuming flows. This illustrates the
composition model rather than prescribing specific wiring.

Network transports may require serialization and destination resolution.
Those behaviors should remain independently configurable where applicable.

Batching, retries, timeouts, transport client management, and specific
component event contracts are outside the scope of this decision.

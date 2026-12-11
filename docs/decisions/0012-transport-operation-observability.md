---
title: Transport Operation Observability
type: adr
status: accepted
date: 2026-12-10
tags:
  - observability
  - transport
---

# Transport Operation Observability

## Context

Transport components perform operations that are distinct from the processing
and propagation of Synaptik events.

These operations may include message receipt, publication, acknowledgement,
rejection, and other activities specific to the underlying transport.

Consumers may need to observe these operations independently of Synaptik
event operations.

## Decision

This decision extends
[Synaptik Event Observability](0011-synaptik-event-observability.md) by
establishing observability requirements specific to transport operations.

Transport Channels and Transport Gateways must expose notifications
representing meaningful transport operations and their outcomes.

Transport components must:

- Distinguish transport operation notifications from Synaptik event notifications.
- Reuse notification contracts for semantically equivalent transport operations.
- Emit notifications consistent with the transport's supported semantics and
  configured behavior.
- Respect established execution and failure propagation boundaries.
- Not imply guarantees beyond those provided by the represented transport
  operation.

Successful event processing and successful completion of associated transport
operations must be represented as distinct outcomes. A subsequent transport
failure must not retroactively represent successful event processing as
unsuccessful.

Transport components using the same transport must share applicable transport
notification contracts.

Transport-specific notifications must complement, rather than replace,
applicable Synaptik event notifications.

The code defines the authoritative notification names, payload types, and
emission conditions.

## Rationale

Separating transport observability from Synaptik event observability allows
consumers to independently monitor transport activities and event processing.

Consistent notification contracts reduce coupling between consumers and
individual transport component implementations.

Accurately representing transport operation outcomes prevents consumers from
inferring delivery or processing guarantees that the transport does not provide.

## Consequences

- Transport operations can be observed independently of Synaptik event operations.
- Components using the same transport provide consistent notifications for
  equivalent operations.
- Transport-specific capabilities can be exposed without modifying canonical
  Synaptik event notification contracts.
- Notification semantics must reflect the actual guarantees of the transport
  operation.

## Implementation guidance

A Transport Gateway may emit `message:received` upon receiving a transport
message, independently of emitting `event:received` upon successfully
constructing a Synaptik event.

A failure during deserialization must not be reported as a failure to receive
the transport message.

A Transport Channel reporting successful publication must not imply that the
published message has been received or processed by a consumer.

If an HTTP Gateway successfully processes an event but subsequently fails
to write the response, the response failure must not be represented as a
failure of event processing.

---
title: Gateway Abstraction
type: adr
status: accepted
date: 2026-12-06
tags:
  - gateways
  - event-propagation
---

# Gateway Abstraction

## Context

Gateways initiate event propagation from sources that may generate events
internally or introduce events from outside a flow. Their execution mechanisms
and lifecycle requirements may differ.

## Decision

A Gateway is a component responsible for originating events or introducing
events into a Synaptik flow and initiating their propagation.

Gateways must:

- Initiate event propagation through a configured EventHandler.
- Own the execution boundary for the flows they initiate.
- Handle failures returned through that boundary according to their defined
  behavior, consistent with the
  [failure propagation contract](0002-event-handler-failure-propagation.md).
- Delegate independently variable responsibilities to configurable components
  where applicable and provide sensible defaults wherever possible.
- Adhere to the [component event emission contract](0003-component-event-emission.md).
- Adhere to the [execution strategy requirements](0006-execution-strategies-for-event-propagation.md)
  when initiating propagation of multiple events.

### Construction contract

Gateways must accept a configured EventHandler through the required
`handler` constructor option. Gateway-specific constructor options extend
the common Gateway options contract:

```typescript
interface GatewayOptions<T extends Event = Event> {
  handler: EventHandler<T>;
}
```

### Execution boundaries

A Gateway owns the execution boundary, not the flow itself. Responsibility
for subsequent propagation belongs to the configured EventHandler and
downstream components.

A Gateway does not inherently require an external source, transport,
serialization, polling mechanism, or managed lifecycle.

Gateways are not required to expose a common Gateway-specific runtime
interface. Gateways requiring managed execution must adhere to applicable
component lifecycle contracts. Starting and stopping a component are
lifecycle responsibilities rather than Gateway-specific responsibilities.

## Rationale

Separating flow initiation from downstream propagation allows Gateways to
operate with different event sources while preserving a consistent
construction and execution contract.

Separating lifecycle management from the Gateway abstraction allows lifecycle
contracts to be shared with other components.

## Consequences

- Consumers configure the initial EventHandler consistently across Gateways.
- Gateway-specific execution and failure semantics must be defined.
- Internally generated and externally received events can use the same
  Gateway abstraction.
- Lifecycle management does not require a separate Gateway runtime interface.

## Alternatives considered

Requiring a common Gateway runtime interface would impose shared operations
on components whose initiation mechanisms may differ, or duplicate existing
component lifecycle contracts.

Restricting Gateways to external event sources would exclude components that
originate events internally despite their equivalent role in initiating flows.

## Implementation guidance

Transport-specific receipt, acknowledgement, redelivery, polling, and
representation conversion are outside the scope of this decision. Detailed
component lifecycle requirements are also outside its scope.

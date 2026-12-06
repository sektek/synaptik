---
title: Transport Serialization and Transformation
type: edr
status: accepted
date: 2026-12-06
tags:
  - transports
  - serialization
  - transformation
---

# Transport Serialization and Transformation

## Context

Transport Channels and Transport Gateways may need to convert between
Synaptik events and transport-specific representations. Consumers may need
to customize the encoding of message data independently of the mapping
between events and transport messages.

Combining these responsibilities into a single customization point can
require consumers to duplicate otherwise suitable transport behavior.

## Decision

Serialization and transformation are distinct responsibilities within
[Transport Channels](0007-transport-channel-abstraction.md) and
[Transport Gateways](0009-transport-gateway-abstraction.md).

Serialization and deserialization convert data between in-memory and
transport-compatible representations. Transformation converts between
Synaptik events and transport-specific data structures, including relevant
metadata.

Where applicable, these responsibilities must be independently configurable.

### Requirements

Transport Channels and Transport Gateways must:

- Expose independent configuration options for serialization,
  deserialization, and transformation, as applicable.
- Provide sensible defaults consistent with common usage of the transport.
- Allow consumers to replace one behavior without reimplementing another.
- Make relevant transport metadata available to transformation components.
- Preserve the [failure propagation](0002-event-handler-failure-propagation.md)
  and [component event emission](0003-component-event-emission.md) contracts.

Components must not require serialization or transformation where the
transport does not require them.

These requirements apply the general SEKTEK engineering decision on
independently replaceable behaviors and sensible defaults to transport
representation conversion.

## Rationale

Transport interoperability should not require consumers to duplicate
unrelated component behavior. Separating these responsibilities allows
existing components to accommodate different data formats and external
systems through composition.

## Consequences

- Consumers can customize serialization and deserialization independently
  of event transformation.
- Default behavior remains available when only one responsibility is
  customized.
- Transport implementations must expose appropriate configuration points
  and make relevant metadata available for transformation.
- Transports that do not require representation conversion need not
  introduce unnecessary conversion components.

## Alternatives considered

Exposing a single combined conversion component would allow customization
but require consumers to reproduce unrelated conversion behavior when
only the encoding or event mapping needs to change.

## Implementation guidance

For a Transport Gateway, replacing JSON deserialization with another
deserialization format must not require replacing the transformation
responsible for constructing a Synaptik event, provided the deserialized
data satisfies the transformation's input contract.

Similarly, a Transport Channel must allow consumers to customize message
body serialization without reimplementing the transformation responsible
for constructing the transport message, provided the serialized
representation is supported by the transport.

These examples illustrate independent customization rather than prescribe
a specific implementation. This decision does not mandate interface names,
provider types, or a fixed order of operations. The appropriate conversion
mechanisms and ordering depend on the transport.

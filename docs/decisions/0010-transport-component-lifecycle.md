---
title: Transport Component Lifecycle
type: adr
status: accepted
date: 2026-12-08
tags:
  - lifecycle
  - transport
---

# Transport Component Lifecycle

## Context

Transport components may require initialization and shutdown of resources
such as connections, subscriptions, polling processes, and transport clients.

Lifecycle requirements vary between transports and should not introduce
unnecessary lifecycle obligations for components that do not require them.

## Decision

This decision extends Utility Belt's
[Component Lifecycle](https://github.com/sektek/utility-belt/blob/main/docs/decisions/0003-component-lifecycle.md)
and [Lifecycle Orchestration](https://github.com/sektek/utility-belt/blob/main/docs/decisions/0004-lifecycle-orchestration.md)
decisions by establishing lifecycle requirements specific to Synaptik
transport components.

Transport Channels and Transport Gateways must implement the applicable
Utility Belt lifecycle interfaces when their responsibilities require
initialization or shutdown.

Transport components must:

- Complete required initialization before reporting successful startup.
- Manage the lifecycle of resources they own.
- Not assume lifecycle ownership of externally managed resources.
- Define their behavior when invoked outside their operational lifecycle.
- Define how in-flight operations are handled during shutdown.

Transport components must not require orchestration through a
`ProcessManager` to function correctly.

Lifecycle operations and notifications must adhere to the applicable Utility
Belt lifecycle contracts.

## Rationale

Consistent lifecycle contracts allow transport components to participate in
application lifecycle orchestration without coupling them to a particular
transport, deployment environment, or orchestration mechanism.

Explicit resource ownership prevents components from inadvertently
disrupting resources shared with other components.

## Consequences

- Transport components can participate in lifecycle orchestration through
  `ProcessManager`.
- Components without lifecycle requirements remain free of unnecessary
  lifecycle interfaces.
- Shared transport resources can be managed independently.
- Shutdown behavior must be explicitly defined.

## Implementation guidance

A Transport Gateway responsible for polling must manage the lifecycle of its
polling process independently of the lifecycle of its transport client.

A Transport Channel receiving an externally managed connection must not
assume responsibility for closing that connection.

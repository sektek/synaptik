---
title: Component Event Emission
type: adr
status: accepted
date: 2026-12-06
tags:
  - observability
  - component-design
---

# Component Event Emission

## Context

Consumers may need to observe the activities and outcomes of individual
components independently of the execution of an event processing flow.

Component event emission provides this capability without requiring changes
to the flow itself.

## Decision

This decision extends the TypeScript
[Component Event Emission](https://github.com/sektek/engineering/blob/main/typescript/decisions/0003-component-event-emission.md)
engineering decision by establishing event emission requirements specific to
Synaptik components.

Channels and Gateways must expose component event emission capabilities.

Component events must represent meaningful activities and outcomes associated
with the component's defined responsibilities.

Component event emission must respect the execution boundaries established by
[EventHandler Failure Propagation](0002-event-handler-failure-propagation.md).

Component event emission is distinct from the propagation of Synaptik events
through an event processing flow.

## Rationale

A consistent observation mechanism allows consumers to observe individual
components without coupling observation to flow execution or requiring
changes to event handling logic.

## Consequences

- Channels and Gateways provide independently observable activities and outcomes.
- Component notifications accurately reflect individual component responsibilities.
- Component event emission does not establish additional execution or delivery
  guarantees.

## Implementation guidance

A Channel must not emit a failure notification representing its own operation
when the failure occurred during downstream execution outside its defined
responsibilities.

Components such as Providers and Predicates do not require event emission
solely because they participate in a Synaptik flow.

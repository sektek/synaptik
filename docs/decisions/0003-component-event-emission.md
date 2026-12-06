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
This includes event handling, transport operations, and component lifecycle
activities.

## Decision

Components that expose observable activities and outcomes use Node.js-compatible
event emission.

Component events describe meaningful activities and outcomes, including
successes and failures, where applicable to the component's responsibilities.

Component event emission is independent of the component's execution
contract. Emitting a failure notification does not replace failure
propagation, and registering a listener does not implicitly suppress it.
See [EventHandler Failure Propagation](0002-event-handler-failure-propagation.md).

Components and their specializations define and document their supported
event names, payloads, and the conditions under which events are emitted.

Component event emission is distinct from the propagation of Synaptik
events through an event processing flow.

## Rationale

A consistent observation mechanism allows consumers to monitor individual
components without coupling observation to flow execution or requiring
changes to event handling logic.

## Consequences

- Consumers can observe component-specific activities and outcomes.
- Gateways and other components can expose lifecycle and operational events
  through the same mechanism.
- Component event contracts must be maintained alongside execution contracts.
- Component event emission does not establish additional execution or
  delivery guarantees.

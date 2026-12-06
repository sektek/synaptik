---
title: EventHandler Failure Propagation
type: adr
status: accepted
date: 2026-12-06
tags:
  - failure-handling
  - component-design
---

# EventHandler Failure Propagation

## Context

EventHandlers may fail while performing their responsibilities or while
delegating work to other components. Composed flows require consistent
failure semantics so that callers can respond to unsuccessful execution.

## Decision

Errors must propagate to the caller unless their suppression or handling
is part of the component's defined behavior.

For asynchronous operations, unhandled errors must be communicated through
rejection of the returned promise. Errors from downstream components
propagate through the call chain to the flow's caller, commonly a Gateway,
unless explicitly handled.

A component may catch and handle errors as part of its defined
responsibility. Suppression is a valid form of handling when it is part
of that responsibility. For example, an ErrorTrapChannel may prevent a
downstream failure from propagating to its caller.

Emitting a component failure notification does not constitute handling
the failure. Registering a listener must not implicitly suppress failure
propagation.

## Rationale

Consistent propagation allows callers to respond to failures without
requiring knowledge of individual components. Explicit error handling
allows flows to establish error boundaries through composition.

## Consequences

- Callers can rely on unhandled failures being propagated.
- Components may intentionally establish error boundaries.
- Successful execution of an error-handling component does not imply
  that all downstream operations succeeded.
- Failures occurring outside an operation's execution boundary require
  semantics appropriate to that component's contract.

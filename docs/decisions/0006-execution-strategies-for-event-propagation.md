---
title: Execution Strategies for Event Propagation
type: edr
status: proposed
date: 2026-12-06
tags:
  - event-propagation
  - execution-strategies
  - concurrency
---

# Execution Strategies for Event Propagation

## Context

Channels may propagate multiple events in response to a received event.
Consumers may have different requirements regarding execution ordering,
parallelism, and concurrency limitations.

Utility Belt provides reusable execution strategies that accommodate these
requirements.

## Decision

Components responsible for propagating multiple events must delegate the
execution of individual propagation operations to a Utility Belt execution
strategy.

The execution strategy must be independently configurable, allowing consumers
to select serial, parallel, concurrency-limited, or other compatible
execution strategies.

Components must provide a sensible default execution strategy appropriate
to their defined behavior.

Components must not independently implement execution scheduling behavior
already provided by Utility Belt execution strategies.

## Rationale

Separating execution strategy from event propagation allows consumers to
control execution characteristics without replacing or modifying the
component's primary behavior.

Reusing Utility Belt execution strategies promotes consistent behavior
across components and avoids duplication of execution management logic.

## Consequences

- Execution behavior is independently configurable.
- Components remain focused on their primary responsibilities.
- New execution strategies can be introduced without modifying individual
  components.
- Ordering and concurrency guarantees depend on the configured execution
  strategy.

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

Synaptik flows are composed of EventHandlers that may delegate event
processing and propagation to other components.

Consistent failure propagation allows flows to establish error-handling
boundaries through composition. Distinguishing component execution from
downstream execution ensures failures are attributed to the appropriate
component responsibilities.

## Decision

This decision extends the general
[Component Failure Propagation](https://github.com/sektek/engineering/blob/main/decisions/0010-component-failure-propagation.md)
engineering decision by establishing failure propagation semantics specific
to Synaptik flows.

Unhandled failures from downstream EventHandlers must propagate through the
call chain to the caller that initiated the flow, commonly a Gateway.

Flows may establish explicit error-handling boundaries through components
whose defined responsibilities include handling or suppressing downstream
failures.

### Execution boundaries

Channels must isolate the execution of their own responsibilities from the
invocation of downstream EventHandlers.

Downstream invocations must not be included within error-handling or
observability boundaries intended to represent the Channel's own
responsibilities, unless managing or observing downstream execution is part
of the Channel's defined behavior.

## Rationale

Consistent failure propagation allows callers to respond to unsuccessful
flow execution without requiring knowledge of individual components.

Explicit error-handling boundaries allow failure-handling policies to be
composed independently of event processing and propagation.

Separating component execution from downstream execution ensures that
failures and observability information accurately represent the
responsibilities of individual components.

## Consequences

- Unhandled failures propagate to the caller that initiated the flow.
- Error-handling boundaries can be established through component composition.
- Successful execution of an error-handling component does not imply that
  all downstream operations succeeded.
- Downstream failures must not be incorrectly attributed to the component
  invoking the downstream EventHandler.
- Observability boundaries must accurately reflect component responsibilities.

## Implementation guidance

A `FilterChannel` must distinguish failures occurring during predicate
evaluation from failures occurring during downstream event propagation.
Error handling and instrumentation specific to predicate evaluation must
not encompass downstream EventHandler invocation.

An `ErrorTrapChannel` may intentionally suppress failures from downstream
EventHandlers, preventing those failures from propagating beyond its
position in the flow.

A Channel whose defined responsibility includes measuring downstream
execution may intentionally include downstream EventHandler invocations
within its observability boundary.

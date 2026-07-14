# ADR-0003: Event Driven Architecture

## Status

Accepted

## Context

Recovery workflows, drive monitoring, and verification progress all benefit from decoupled communication and observable state changes.

## Decision

DRT will use an event-driven architecture for cross-component communication.

## Consequences

- Components can coordinate without tight coupling
- Background activity becomes easier to test and reason about
- Event contracts must be kept stable and documented


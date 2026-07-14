# Architecture

## Overall Architecture

DRT is structured as a layered Windows desktop application with a clear separation between user interface, orchestration, domain logic, services, and infrastructure-adjacent concerns.

The current repository is intentionally bootstrapped only. The architecture described here defines the intended direction for future implementation work.

## Module Responsibilities

- `app.py`: application entrypoint and startup coordination
- `ui/`: Windows desktop presentation layer and user interaction surfaces
- `services/`: application services and workflow orchestration
- `core/`: domain rules, shared contracts, and application primitives
- `events/`: event definitions and application-level communication
- `models/`: structured data models used across the project
- `database/`: persistence integration and storage abstractions
- `plugins/`: future extension points for specialized capabilities
- `utils/`: general-purpose helpers with no domain ownership

## Future Plugin Architecture

The plugin system is expected to support narrowly scoped extensions that can participate in discovery, events, and workflow enrichment without violating layer boundaries. Plugins should remain isolated from direct UI or persistence dependencies unless explicitly permitted through stable interfaces.

## Event Driven Communication

Event-driven communication is the preferred coordination model for asynchronous state changes, workflow progress, monitoring updates, and cross-component notifications. This reduces tight coupling and makes future background processing easier to test.

## Recovery Workflow

The recovery workflow will eventually be composed of bounded steps such as scanning, planning, copying, verification, cleanup, and reporting. Each step should be observable, documented, and independently testable so that the system can evolve safely.


# Copilot Instructions for Drive Recovery Toolkit

## What DRT Is

Drive Recovery Toolkit (DRT) is a professional Windows desktop application project for recovering and migrating data from unstable storage devices such as failing HDDs and USB drives. The project is intentionally designed to be recovery-first, observable, and maintainable.

## Project Philosophy

- Safety before speed
- Recovery-first decision making
- Explicit, testable behavior
- Clear boundaries between layers
- Maintainability over cleverness
- Documentation as part of the product

## Architecture

DRT follows a layered architecture:

- `app.py` coordinates application startup
- `ui/` contains the presentation layer
- `services/` contains orchestration and workflow services
- `core/` contains shared domain rules and primitives
- `events/` contains event contracts and communication models
- `models/` contains structured data definitions
- `database/` contains persistence integration
- `plugins/` contains future extension points
- `utils/` contains small shared helpers

## Coding Standards

- Target Python 3.13
- Use Black and Ruff
- Type hints are mandatory
- Use Google docstrings for public APIs
- Do not use `print()`
- Use `logging` for operational output
- Avoid globals
- Keep code readable and explicit
- Add tests for every new feature

## Naming Conventions

- Use descriptive, intention-revealing names
- Prefer nouns for modules and types
- Prefer verbs for actions and services
- Keep event names descriptive and past-tense where appropriate
- Keep file names stable and predictable

## Folder Responsibilities

- `core/`: shared domain concepts and rules
- `database/`: persistence boundaries and adapters
- `events/`: event definitions and messaging contracts
- `models/`: structured data objects
- `plugins/`: extension points and integrations
- `services/`: application workflows and orchestration
- `ui/`: Windows desktop interface code
- `utils/`: generic helpers only
- `tests/`: automated tests
- `docs/`: architecture, planning, and governance documentation

## Git Workflow

- Work on a feature branch
- Keep commits focused and descriptive
- Review documentation and code together when they affect the same change
- Stage only the intended files
- Prefer small, reviewable changesets

## Documentation Requirements

- Update docs when architecture changes
- Keep roadmap entries current
- Document public APIs before implementation
- Add ADRs for significant technical decisions
- Keep repository guidance consistent across files

## Testing Expectations

- Every feature should have tests
- Tests should be deterministic and isolated
- Public behavior should be covered first
- Changes to workflow boundaries should be tested at the contract level
- Documentation changes should be reviewed for internal consistency

## AI Contribution Rules

- Do not add recovery logic unless the task explicitly requests it
- Do not add placeholder classes or TODO comments
- Respect layer boundaries
- Do not let recovery code import UI or database modules directly
- Keep changes aligned with the documented roadmap and architecture


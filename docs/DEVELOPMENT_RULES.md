# Development Rules

## Language and Tooling

- Python 3.13
- Black
- Ruff

## Coding Standards

- Type hints are mandatory
- Google docstrings are required for public APIs
- Do not use `print()`
- Use `logging` for operational output
- Avoid globals
- Apply SOLID principles where practical

## Layering Rules

- Recovery engine must never import UI
- Recovery engine must never import database
- Public APIs require documentation
- Every feature should have tests

## Implementation Expectations

- Prefer small, explicit modules
- Keep naming consistent and descriptive
- Preserve clear separation of responsibilities
- Keep behavior easy to reason about and easy to review


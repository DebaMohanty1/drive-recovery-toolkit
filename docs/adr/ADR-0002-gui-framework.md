# ADR-0002: GUI Framework

## Status

Accepted

## Context

DRT is intended to be a Windows desktop application with a professional user experience and a clear separation between presentation and orchestration layers.

## Decision

The project will standardize on PySide6 for the GUI layer.

## Consequences

- The UI can follow Qt conventions and desktop-native interaction patterns
- The application can support a structured widget-based interface
- UI code should remain isolated from recovery engine internals


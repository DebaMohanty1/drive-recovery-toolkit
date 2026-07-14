# API Spec

## Status

This document describes planned public APIs only. No implementation is included in this commit.

## RecoveryEngine

### Responsibility

Coordinate recovery workflow execution, state transitions, and orchestration of domain operations.

### Planned Methods

- `start()`
- `pause()`
- `resume()`
- `stop()`
- `get_status()`

### Planned Events

- `recovery_started`
- `recovery_progressed`
- `recovery_paused`
- `recovery_resumed`
- `recovery_completed`
- `recovery_failed`

### Planned Exceptions

- `RecoveryEngineError`
- `RecoveryEngineStateError`

## DriveScanner

### Responsibility

Discover drives, enumerate scan targets, and produce structured scan results.

### Planned Methods

- `scan()`
- `refresh()`
- `get_devices()`

### Planned Events

- `scan_started`
- `scan_progressed`
- `scan_completed`

### Planned Exceptions

- `DriveScannerError`

## JobManager

### Responsibility

Track jobs, lifecycle state, and coordination between recovery-related operations.

### Planned Methods

- `create_job()`
- `update_job()`
- `cancel_job()`
- `list_jobs()`

### Planned Events

- `job_created`
- `job_updated`
- `job_cancelled`

### Planned Exceptions

- `JobManagerError`

## ChunkManager

### Responsibility

Manage chunk sizing, chunk progression, and chunk-related policy decisions.

### Planned Methods

- `set_chunk_size()`
- `get_chunk_size()`
- `next_chunk()`

### Planned Events

- `chunk_size_updated`
- `chunk_advanced`

### Planned Exceptions

- `ChunkManagerError`

## DriveMonitor

### Responsibility

Observe drive presence and surface device state changes to the application.

### Planned Methods

- `start_monitoring()`
- `stop_monitoring()`
- `snapshot()`

### Planned Events

- `drive_connected`
- `drive_disconnected`
- `drive_changed`

### Planned Exceptions

- `DriveMonitorError`

## Verifier

### Responsibility

Validate copied data and compare expected results against observed results.

### Planned Methods

- `verify()`
- `verify_range()`
- `get_verification_result()`

### Planned Events

- `verification_started`
- `verification_progressed`
- `verification_completed`

### Planned Exceptions

- `VerifierError`
- `VerificationFailedError`

## CleanupManager

### Responsibility

Coordinate cleanup actions, session finalization, and operational housekeeping.

### Planned Methods

- `cleanup()`
- `finalize_session()`
- `archive_report()`

### Planned Events

- `cleanup_started`
- `cleanup_completed`

### Planned Exceptions

- `CleanupManagerError`


# Event Replay Platform

**Status:** Planned

## Goal

Provide a reliable control plane for asynchronous work that fails, times out, or needs to be replayed after a bug fix. The platform should let an engineer inspect an event, understand its processing history, and replay it safely without creating duplicate business effects.

## Problem to solve

Event-driven systems commonly accumulate failed messages in retry queues or dead-letter topics. Teams need a consistent way to answer which consumer failed, how many attempts were made, whether the event is safe to retry, and what happened after a replay.

## Intended users

- Backend engineers operating Kafka-based services
- Platform and SRE teams handling failed asynchronous workflows
- Support engineers investigating delayed or missing business actions

## Technical challenges

- Idempotency across retries and replay operations
- Ordering and partition ownership during replay
- Retry backoff, dead-letter storage, and poison messages
- Auditability of every operator action
- Safe operation while consumers are deployed or partially unavailable
- Consistent state across Kafka and PostgreSQL

## MVP scope

- Kafka consumer wrapper with retry and dead-letter handling
- PostgreSQL event and attempt registry
- Idempotency keys and replay tokens
- API for searching, retrying, and replaying events
- Small operator UI showing event history and current state
- Docker Compose environment with Kafka and PostgreSQL
- Go integration tests for duplicate delivery and consumer failure

## Success criteria

- A failed event can be found by ID, correlation ID, or business key.
- A replay produces an audit record and cannot silently run twice.
- The demo includes consumer crashes, retry exhaustion, and a successful replay.
- The README explains the consistency model and the failure trade-offs.

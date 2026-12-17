# Privacy-aware Observability Gateway

**Status:** Planned

## Goal

Create a self-hostable gateway that sanitizes logs and traces before they are forwarded to an observability backend. The gateway should make privacy policies executable, testable, and visible to the engineering team.

## Problem to solve

Application logs and traces often contain email addresses, phone numbers, access tokens, booking references, or request payloads. Once these values enter a central observability system, removing every copy is difficult and access control becomes the only remaining safeguard.

## Intended users

- Backend teams sending structured logs or OpenTelemetry data
- Platform teams managing shared observability infrastructure
- Security and privacy reviewers validating telemetry policies

## Technical challenges

- Preserving useful context after masking sensitive values
- Handling nested JSON, text logs, attributes, and trace baggage
- Avoiding token leakage through error messages and stack traces
- Maintaining throughput and bounded latency under load
- Making rules explainable and versioned
- Preventing the gateway itself from becoming a sensitive-data store

## MVP scope

- OpenTelemetry logs and traces over OTLP
- Rule-based masking for email, phone, token, IP, and configurable patterns
- Hash, redact, and partial-mask actions
- Dry-run mode with counters and sample-safe explanations
- Configuration reload with validation and version history
- Prometheus metrics for dropped, masked, and forwarded records
- Docker Compose demo with a sample Go service

## Success criteria

- Known test fixtures never expose the original sensitive value downstream.
- The gateway reports which rule acted without storing the raw value.
- Throughput and p95 latency are measured in a repeatable benchmark.
- A policy change can be reviewed and rolled back safely.

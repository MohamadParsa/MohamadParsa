# AI Incident Triage

**Status:** Planned

## Goal

Turn logs, traces, alerts, deployments, and runbooks into a concise incident briefing that helps an engineer start investigation faster.

## Problem to solve

The first phase of an incident is often spent collecting context from multiple systems. Duplicate alerts, correlated failures, and recent deployments are difficult to connect quickly, especially when the on-call engineer did not build the affected service.

## Intended users

- On-call backend and platform engineers
- Incident commanders coordinating several teams
- Service owners reviewing recurring operational problems

## Technical challenges

- Correlating signals across different timestamps and identifiers
- Separating symptoms from likely causes
- Controlling hallucinations and unsupported conclusions
- Protecting logs and traces sent to a model
- Producing useful output when telemetry is incomplete
- Keeping incident summaries reproducible as new evidence arrives

## MVP scope

- Ingestion of alert payloads, structured logs, traces, and deployment events
- Time-windowed incident timeline
- Deduplication and clustering of related alerts
- Retrieval of approved runbooks and service ownership data
- AI summary with evidence links and confidence labels
- Feedback from the engineer who reviewed the triage

## Success criteria

- A demo incident produces a timeline, affected services, recent changes, and open questions.
- Every factual statement in the summary links to an input record.
- Unsupported causes are marked as hypotheses.
- Reviewers can rate the summary and correct it without changing source telemetry.

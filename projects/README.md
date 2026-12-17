# Backend and AI project proposals

These are planned open-source projects for exploring practical problems in backend reliability, release safety, privacy, and developer productivity.

Each proposal records the problem, intended users, technical challenges, MVP boundary, and measurable success criteria. The documents describe planned work and do not claim that an implementation already exists.

| Project | Main problem | Primary areas |
| --- | --- | --- |
| [Event Replay Platform](01-event-replay-platform.md) | Recovering failed asynchronous work safely | Go, Kafka, PostgreSQL, reliability |
| [Privacy-aware Observability Gateway](02-privacy-aware-observability-gateway.md) | Preventing sensitive data from reaching logs and traces | Go, OpenTelemetry, privacy |
| [AI-assisted Feature Flag Platform](03-ai-assisted-feature-flag-platform.md) | Shipping changes gradually with safer configuration | Go, Redis, rollout automation, AI |
| [AI Incident Triage](04-ai-incident-triage.md) | Turning noisy production signals into an actionable incident summary | AI, logs, traces, operations |
| [AI API Migration Assistant](05-ai-api-migration-assistant.md) | Explaining API breaking changes and migration work | OpenAPI, protobuf, CI, AI |
| [AI Log and PII Analyzer](06-ai-log-and-pii-analyzer.md) | Finding personal and secret data in application logs | Go, detection rules, local AI |
| [AI Release Risk Analyzer](07-ai-release-risk-analyzer.md) | Estimating release risk from code and operational history | GitHub, CI, incident data, AI |

## Shared principles

- Keep the first release small enough to run locally with Docker Compose.
- Make decisions explainable through stored evidence and deterministic rules.
- Keep AI suggestions reviewable and reversible.
- Include integration tests, failure scenarios, and operational documentation.
- Avoid using real customer data in examples or test fixtures.

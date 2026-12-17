# AI API Migration Assistant

**Status:** Planned

## Goal

Detect API compatibility problems and generate a practical migration guide for the teams that consume a changed REST or gRPC service.

## Problem to solve

Schema diff tools can identify that an API changed, but they rarely explain which consumers are affected, why the change is breaking, or what implementation steps are needed to migrate safely.

## Intended users

- API owners evolving OpenAPI or protobuf contracts
- Teams consuming internal REST and gRPC services
- Reviewers checking compatibility in pull requests

## Technical challenges

- Distinguishing breaking, conditionally breaking, and safe changes
- Mapping changed fields and methods to known consumers
- Handling generated clients and versioned contracts
- Keeping generated guidance aligned with repository evidence
- Making AI output precise enough for code review
- Running consistently in CI without exposing private source code externally

## MVP scope

- OpenAPI and protobuf input
- Deterministic compatibility analysis
- Consumer registry based on repository metadata
- GitHub Actions integration that comments on pull requests
- AI explanation of affected consumers and migration steps
- Links to changed schemas, tests, and generated examples

## Success criteria

- Known breaking changes fail CI with an actionable explanation.
- Safe changes do not create noisy review comments.
- Generated migration steps reference real fields, methods, and consumers.
- The same inputs produce a repeatable report for audit and review.

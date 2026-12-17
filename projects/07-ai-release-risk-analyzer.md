# AI Release Risk Analyzer

**Status:** Planned

## Goal

Estimate the operational risk of a proposed release and produce a reviewable checklist for rollout and monitoring.

## Problem to solve

A pull request may touch a critical service, database migration, or shared contract without making the operational impact obvious. Reviewers often rely on incomplete context from code diffs and recent incidents.

## Intended users

- Backend teams reviewing release candidates
- Platform engineers planning rollout and rollback
- Engineering leads coordinating changes across services

## Technical challenges

- Connecting code changes to services, dependencies, and ownership
- Using incident history without treating correlation as proof
- Detecting risky migrations and configuration changes
- Calibrating risk scores against real outcomes
- Keeping the recommendation explainable and resistant to noisy history
- Preventing an AI score from becoming an automatic release gate without review

## MVP scope

- GitHub pull request and commit ingestion
- Service and ownership metadata
- Change categories for API, database, dependency, configuration, and infrastructure files
- Retrieval of recent incident and deployment summaries
- Explainable risk score with evidence and uncertainty
- Suggested canary duration, metrics, and rollback checklist
- GitHub Actions report for pull request review

## Success criteria

- The report identifies the main risk factors and changed services for a sample release.
- Each score component links to a diff, metadata record, or incident summary.
- Reviewers can override the recommendation and record the reason.
- Historical evaluation measures whether high-risk predictions correlate with operational issues.

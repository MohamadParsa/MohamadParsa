# AI Log and PII Analyzer

**Status:** Planned

## Goal

Find personal data, credentials, and other sensitive values in application logs by combining deterministic detectors with a local or self-hosted AI model.

## Problem to solve

Regex rules catch known formats, but real log messages contain context, transformed identifiers, nested payloads, and new data types. Teams need broader detection without sending raw logs to an external model by default.

## Intended users

- Developers reviewing logging changes
- Platform teams scanning archived telemetry
- Privacy and security teams validating data handling

## Technical challenges

- Detecting context-dependent sensitive data without over-redacting
- Combining rules, classifiers, and AI confidence scores
- Keeping raw log content local during analysis
- Measuring false positives and false negatives
- Handling multilingual and structured log content
- Explaining why a value was flagged

## MVP scope

- CLI and Go library for JSON and line-oriented logs
- Built-in detectors for email, phone, tokens, credentials, and identifiers
- Custom detector configuration
- Optional local-model inference for ambiguous fields
- Findings with location, detector, confidence, and suggested action
- Safe synthetic fixtures and a benchmark dataset
- CI mode for scanning new log samples or fixtures

## Success criteria

- The analyzer identifies all seeded sensitive values in the benchmark.
- Findings never include the full original secret in reports.
- Every AI finding includes confidence and detector evidence.
- A team can run the complete scan without sending logs outside its environment.

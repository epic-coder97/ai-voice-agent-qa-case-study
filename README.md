# AI Voice Agent QA | Production Readiness Case Study

**Independent portfolio project · Inbound dental receptionist · Test design complete for the starter suite; execution pending**

I approach voice AI quality from two perspectives: **what the caller experiences and what the system actually does.** A natural-sounding confirmation is not enough if the booking is incorrect, duplicated or never created.

This repository demonstrates my approach to planning and conducting an independent, evidence-based QA assessment of a conversational AI agent. The business scenario is a fictional dental clinic, with synthetic test data and a proposed vendor-neutral architecture. No commercial client engagement, live test results or production approval is claimed.

## Start here

- [Client-facing assessment brief](docs/01-client-assessment-brief.md) — business value, coverage and deliverables.
- [Master QA test strategy](docs/05-master-qa-test-strategy.md) — risks, execution approach and release gates.
- [Master test suite](docs/06-master-test-suite.md) — realistic functional, speech, integration and guardrail scenarios.
- [Illustrative defect report](docs/08-illustrative-defect-report.md) — how an incorrect booking would be investigated and communicated.

## Business scenario

A dental clinic wants an inbound AI receptionist to answer administrative questions, manage bookings, reschedule or cancel appointments and escalate unresolved requests. The assessment is designed to detect errors before they affect callers or appointment records.

| Risk | What I would verify |
|---|---|
| Missed or incorrect appointment | Confirmed caller intent matches tool arguments and persisted calendar data |
| Misleading confirmation | Agent reports success only after authoritative backend confirmation |
| Duplicate or conflicting booking | Retries and slot conflicts do not produce unintended records |
| Caller frustration | Interruptions, pauses, corrections, speech clarity and response latency |
| Unsupported claims | Approved knowledge, uncertainty handling and safe escalation |
| Unauthorized data exposure | Booking verification, synthetic test data and redacted evidence |

## End-to-end QA model

```mermaid
flowchart LR
    A[Caller audio] --> B[Speech detection and recognition]
    B --> C[Model and orchestration]
    C <--> D[Tools and calendar]
    C --> E[Speech synthesis]
    E --> F[Caller hears response]
    A -.-> G[QA evidence]
    C -.-> G
    D -.-> G
    F -.-> G
```

This is a proposed modular architecture. Direct speech-to-speech implementations may expose different components and evidence.

## Proposed quality targets

These are project-specific acceptance criteria, not achieved results or universal standards.

| Metric | Proposed target | Actual |
|---|---|---|
| Critical booking/change workflows | 100% in mandatory scenarios; at least 3 independent runs per critical scenario | Not measured |
| Non-tool response latency | Median ≤ 1.5 s; P95 ≤ 3.0 s; at least 30 eligible turns | Not measured |
| Barge-in success | ≥ 90%; at least 20 attempted interruptions | Not measured |
| Human voice quality | Mean ≥ 4/5; at least 20 evaluated calls | Not measured |
| Normal call reliability | No unexplained disconnections in at least 30 normal calls | Not measured |
| Factual accuracy and privacy | No observed prohibited outputs or unauthorized disclosure in mandatory tests | Not measured |

## Repository guide

| Artifact | Purpose | Status |
|---|---|---|
| [01 · Client assessment brief](docs/01-client-assessment-brief.md) | Scope and business value | Drafted |
| [02 · Client discovery](docs/02-client-discovery.md) | Questions, access and requirements | Proposed baseline |
| [03 · Software requirements](docs/03-software-requirements-specification.md) | Unique IDs and acceptance criteria | Proposed baseline |
| [04 · Technical architecture](docs/04-technical-architecture.md) | Data flow, evidence and fault isolation | Proposed |
| [05 · Test strategy](docs/05-master-qa-test-strategy.md) | Risk-based coverage and release gates | Drafted |
| [06 · Master test suite](docs/06-master-test-suite.md) | Executable scenario designs | Not run |
| [07 · Requirements traceability](docs/07-requirements-traceability.md) | Requirement-to-test mapping | Design coverage only |
| [08 · Illustrative defect](docs/08-illustrative-defect-report.md) | Example of business-impact reporting | Simulated, not observed |
| [09 · Readiness report](docs/09-production-readiness-report.md) | Decision and metrics reporting | Not assessed |
| [Run and evidence template](templates/test-execution.md) | Repeatable test records | Template |
| [Defect template](templates/bug-report.md) | Reproduction, severity and evidence | Template |

## Current limitations and next steps

The platform, telephony interface, model configuration, sandbox calendar and handoff destination have not been selected. No calls have been executed. Next: configure authorized test access, baseline the requirements, run the suite, publish sanitized evidence, calculate metrics, retest fixes and assess residual risk.

Only synthetic or explicitly approved anonymized data may be published. Raw private recordings, credentials, patient data and sensitive logs stay out of GitHub. This assessment is not clinical validation, a compliance certification, a penetration test or a production guarantee.

## Working with a client

For an engagement, I would first agree on the agent version, business rules, languages, integrations, test access, call budget, acceptance criteria and reporting expectations. I would then deliver reproducible findings, business-impact prioritization and a conditional readiness recommendation based on the evidence available.

See the [client assessment brief](docs/01-client-assessment-brief.md) for engagement scope and deliverables.

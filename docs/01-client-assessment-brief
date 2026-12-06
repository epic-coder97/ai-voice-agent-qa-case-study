# 01 — AI Voice Agent QA Assessment | Client Brief

**Engagement type:** Independent quality assessment and production readiness review  
**Portfolio example:** Inbound AI dental receptionist  
**Status:** Proposed assessment; execution pending

## Executive overview

An AI agent can sound confident and professional while booking the wrong appointment, losing caller corrections or confirming a failed integration. My QA approach is designed to uncover these failures by examining the conversation and the resulting business action together.

This portfolio uses a fictional dental clinic and synthetic caller data to demonstrate the assessment methodology. It does not represent a completed client engagement. The same discovery and testing framework can be adapted to other inbound service agents once their business rules and technology are agreed.

## What the assessment is designed to protect

| Business objective | QA validation | Potential impact of failure |
|---|---|---|
| Accurate appointments | Verify date, time, service and persisted record | Missed appointments and rework |
| Reliable changes | Verify correct cancellation/reschedule and old/new slot state | Lost or conflicting appointments |
| Trustworthy conversations | Check approved facts, confirmations and fallback | Customer confusion and loss of trust |
| Usable call experience | Evaluate response delay, barge-in, pauses, accents and noise | Repeat calls, frustration or abandonment |
| Reliable integrations | Inspect tool calls, timeouts and duplicate handling | False success and inconsistent records |
| Safe escalation and privacy | Check authorized handoff, verification and data boundaries | Unresolved requests or unauthorized disclosure |

## Assessment scope

Functional workflows; conversational behavior; speech recognition and clarity; caller-perceived latency and reliability; calendar integration; tool failure recovery; approved business information and privacy guardrails. Optional CRM/webhook coverage depends on the implementation. English is the initial portfolio language; other languages and outbound workflows are not included. No clinical diagnosis validation, formal compliance certification, penetration testing or load testing.

## How I would conduct the engagement

1. **Discovery and baseline:** agree on expected workflows, supported languages, business rules, access, call volume and measurable acceptance criteria.
2. **Risk-based test design:** cover common journeys, edge cases, negative scenarios and critical failure paths; map test cases to requirements.
3. **Controlled execution:** use authorized sandbox endpoints, synthetic fixtures, reproducible calls and independent repetitions.
4. **Evidence-based investigation:** compare caller audio, transcript, available component events, tool arguments, responses and backend records; separate observations from hypotheses.
5. **Reporting and retest:** prioritize defects by business impact, share reproducible evidence, retest fixes and assess remaining risks against agreed release gates.

## Client deliverables

| Deliverable | What it provides |
|---|---|
| Requirements and coverage matrix | Agreed behaviors and traceability to test scenarios |
| Test strategy and execution report | Scope, environment, tests, outcomes and blocked coverage |
| Defect register | Severity, observed impact, reproduction steps and sanitized evidence |
| Quality scorecard | Metric definitions, sample sizes, targets and observed results |
| Regression and readiness report | Fix verification, open risks and conditional release recommendation |

## Inputs needed from the client

Authorized staging/test agent and sandbox records; versioned business rules and knowledge base; integration details and read-only backend evidence; access to permitted audio, transcript and tool logs; agreed test numbers, usage limits, retention policy, escalation contact and sign-off owner. Access gaps are documented rather than treated as passes.

## Engagement boundaries

The number of agents, builds, languages, calls, integrations, retest rounds, dates, platform usage charges and exclusions should be agreed before quoting. No fixed price, delivery timeline or production reliability guarantee is implied by this brief. Findings relate to the tested configuration and sample; final release authority remains with the client.

## Portfolio evidence

Review the [test strategy](05-master-qa-test-strategy.md), [test suite](06-master-test-suite.md), [traceability matrix](07-requirements-traceability.md) and [illustrative defect](08-illustrative-defect-report.md). The [readiness report](09-production-readiness-report.md) is intentionally unpopulated until actual authorized testing takes place.

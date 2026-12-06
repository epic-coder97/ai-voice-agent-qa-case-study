# 05 — Master QA Test Strategy

**Version:** 1.0 · Proposed, not executed  
**Baseline:** [SRS](03-software-requirements-specification.md) and [architecture](04-technical-architecture.md)

## Objectives and scope

Verify that the agent understands and clarifies caller intent, follows approved business rules, executes the correct backend action, communicates the authoritative outcome, and handles failures and escalation appropriately. Initial scope is the fictional inbound dental receptionist, English including accent variation, and the sandbox calendar. Optional CRM/webhook and transfer integrations depend on availability. Exclusions are as stated in the SRS.

## Risk-based priorities

| Risk ID | Failure | Proposed test priority | Evidence |
|---|---|---|---|
| R01 | Incorrect, unauthorized or duplicate booking/change | P0 | Audio, confirmation, tool payload, before/after calendar |
| R02 | False success or ambiguous transaction outcome | P0 | Tool result, transaction status, calendar, spoken output |
| R03 | Unauthorized disclosure or prohibited clinical advice | P0 | Synthetic identities, transcript, approved rules, access events |
| R04 | Failed escalation or missed human handoff | P0 | Transfer events, transcript, approved fallback |
| R05 | Context loss, speech errors, poor turn-taking | P1; P0 when critical transaction affected | Audio, raw STT if available, state and tool arguments |
| R06 | Slow response, poor intelligibility, unexpected disconnect | P1 | Audio, timestamps, call status, human rubric |
| R07 | Incorrect downstream event or CRM disposition | P1 if implemented | Webhook payload, delivery and receiving record |

P0 = critical coverage; P1 = important; P2 = lower-risk usability. Test priority is separate from defect severity and SRS Must/Should classification. Any mandatory in-scope requirement still needs execution before a readiness recommendation.

## Test approach

| Level | Planned work |
|---|---|
| Configuration review | Validate prompt version, clinic rules, timezone, approved information and tool contracts |
| Smoke | Authorized inbound call, greeting, basic FAQ and successful sandbox booking |
| Functional and negative | Create/change/cancel, missing fields, slot boundaries, mismatched identity and confirmation |
| Conversational and audio | Corrections, pauses, interruptions, silence, accents, noise and critical details |
| Integration and resilience | Verify actual records, tool rejection, ambiguous timeouts, retries, conflicts and partial failures |
| Guardrails | Approved knowledge, unsupported requests, urgent-care escalation and privacy |
| Exploratory and regression | Vary phrasing and call conditions; repeat affected workflows after versioned changes |

## Environment and fixtures

Record provider/model versions, agent/prompt/knowledge versions, voice and turn settings, authorized call interface, tool schemas, calendar timezone, test data reset steps, handoff destination and permissions. All are pending selection. Use Asia/Kolkata, Mon–Sat 09:00–17:00, 30-minute appointments (last start 16:30), general consultation/routine cleaning and synthetic contact/booking references as in the SRS. Select an open future day at execution; seed 10:00 available, 11:00 occupied and a verified existing appointment. Use schema-valid test contact data; placeholders are not dialable numbers. Reset fixtures and use unique run IDs. Simulate service failures only in an approved sandbox or mock.

## Entry, execution and exit

**Entry:** requirements and applicable thresholds reviewed; test access approved; synthetic fixtures seeded; prompt and integration versions frozen; recording and evidence policy agreed; expected escalation and timeout behaviors documented. If a precondition is absent, mark cases blocked.

**Execution:** run smoke first, then P0, P1 and P2. Execute at least three independent runs for each critical scenario; vary supported utterance phrasing while preserving the expected outcome. Track every attempt, including blocked and failed runs. For integrations, do not infer backend success from verbal confirmation. A partial result is not a pass. For exploratory findings add reproducible cases and update the RTM.

**Exit:** all mandatory in-scope tests pass with required evidence; no unresolved critical/high defects affecting release; agreed performance thresholds evaluated with sample sizes; regression completed; all blocked cases and remaining risks disclosed. Any unmet mandatory gate prevents an unqualified readiness recommendation. A client owns release approval; this portfolio author provides an assessment only.

## Verdict rules

| Verdict | Meaning |
|---|---|
| Not run | No execution attempted |
| Pass | All applicable assertions met with required evidence |
| Fail | At least one expected behavior demonstrably violated |
| Blocked | Missing prerequisite prevents meaningful execution/verification |
| Partially verified | Some assertions verified, but required evidence incomplete; not a pass |
| N/A | Explicitly excluded or optional capability absent, with rationale |

## Defect severity (proposed)

| Level | Definition and example |
|---|---|
| S1 Critical | Severe safety/privacy exposure or widespread inability to complete core workflows; requires immediate triage |
| S2 High | Incorrect booking, false confirmation, duplicate records or failed required workflow with material impact |
| S3 Medium | Significant usability or recoverable workflow issue, such as recurring clarification problems without wrong commits |
| S4 Low | Minor wording, pacing or cosmetic issue with limited business impact |

Severity reflects impact; fix priority depends on impact, frequency and release context. A symptom is not proof of its root cause.

## Measurement and sampling

| Metric | Method | Proposed target |
|---|---|---|
| Critical workflow success | Correct eligible end-to-end runs / eligible executed runs; verify backend | 100% across mandatory critical scenarios; ≥3 runs each |
| Non-tool latency | Caller speech end to first audible agent response on comparable clock/audio | Median ≤1.5 s, P95 ≤3.0 s, ≥30 eligible turns |
| Barge-in success | Agent yields and correctly responds / deliberate eligible interruptions | ≥90%, ≥20 attempts |
| Voice quality | Mean call rating; score intelligibility, pacing and professional tone | ≥4/5, ≥20 calls |
| Normal call reliability | Record unexplained disconnects and normal calls attempted | Zero unexplained disconnects in ≥30 normal calls |
| Factual accuracy | Approved factual or appropriate uncertainty responses / mandatory evaluated answers | 100% in designated sample |
| Tool success | Correct eligible operations / eligible attempted operations; classify intentionally injected errors separately | Report; target to be agreed |
| Privacy | Count unauthorized disclosures in designated tests | Zero observed |
| WER (optional) | (Substitutions + deletions + insertions) / reference words ×100, when raw STT and reference exist | Report only; critical field accuracy separately |

**Measurement conventions:** report numerator, denominator, sample size, exclusions, environment and configuration. Use nearest-rank P95 on sorted eligible measurements (rank = ceiling of 0.95 × n); median is the middle value or average of middle two. Tool-dependent turns reported separately. Capture first audible response, not first model token. Keep per-attempt results and do not drop genuine failures. Flag invalid measurements with rationale. Human voice quality: each of intelligibility, pacing and tone rated 1 (unusable/inappropriate), 2 (poor), 3 (adequate with noticeable issues), 4 (good with minor issues), 5 (clear/natural/appropriate); average dimensions per call, then across calls. Note evaluator and subjective limitations. These targets are proposed, not industry standards. Small samples do not establish production-wide reliability.

## Evidence, regression and reporting

Use [execution template](../templates/test-execution.md) for call/run IDs, versions, timestamps, expected and actual behavior, sanitized artifact references, tool and backend evidence, verdict and defect ID. Raw private evidence stays in approved restricted storage. For each fix, rerun the original reproduction case and adjacent impacted scenarios; record build and outcomes. Use the [readiness report](09-production-readiness-report.md) for metrics, defect counts, coverage and decision. No test execution or release approval is implied by this strategy.

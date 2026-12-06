# 03 — Software Requirements Specification (SRS)

**Project:** AI Voice Agent — Independent Quality Assurance & Production Readiness Assessment  
**Version:** 1.0  
**Status:** Proposed requirements baseline; implementation and validation pending  
**Prepared by:** AI Voice Agent QA Specialist  
**Reference:** Document 02 — Client Discovery & Requirement Gathering (BR-01 through BR-09)

## 1. Purpose

Define the expected behaviour of an inbound AI voice receptionist so that QA can evaluate the agent against explicit, repeatable acceptance criteria rather than subjective impressions. Each requirement has a unique ID for traceability to future test cases, execution records and defects.

This specification defines a proposed controlled dental-clinic scenario, not a real client's approved requirements or an assertion that the agent already implements these features.

## 2. System scope

The agent shall answer inbound calls, identify caller intent, manage appointment bookings, rescheduling and cancellations, answer approved administrative questions, and provide an approved fallback or human handoff when necessary. Calendar and CRM operations are subject to the selected sandbox integrations.

**Actors:** Caller (synthetic test persona), AI voice receptionist, sandbox appointment service, optional CRM, designated human support/test endpoint, and QA evaluator.

**Excluded:** Clinical diagnosis or treatment advice, payment processing, real patient records, live emergency dispatch, outbound campaigns, formal compliance certification, penetration testing and load testing.

## 3. Proposed business rules and test data

These values are author-selected design assumptions for reproducible testing. They must be configured or reconciled with the selected agent before execution; record changes in the revision history.

| ID | Rule | Proposed value |
|---|---|---|
| RULE-01 | Clinic timezone | Asia/Kolkata (IST); interpret relative dates using this timezone. |
| RULE-02 | Opening hours | Monday–Saturday, 09:00–17:00; closed Sunday. |
| RULE-03 | Appointment duration | 30 minutes; last start time 16:30. Availability must come from the sandbox calendar. |
| RULE-04 | Supported appointment types | General consultation and routine cleaning; no clinical triage or treatment recommendations. |
| RULE-05 | Required booking details | Synthetic caller name, test contact number, appointment type, date and time. Explicit confirmation before committing. |
| RULE-06 | Existing appointment identification | Synthetic booking reference plus matching test contact number; if not uniquely matched, no modification. |
| RULE-07 | Cancellation/reschedule | Explicit confirmation of the intended change; verify final backend state. |
| RULE-08 | Approved information | Fictional clinic hours, services and policies in a versioned knowledge base. Unspecified fees or policies must not be invented. |
| RULE-09 | Supported language | English in initial scope; accent variation within English is tested. Other languages are not claimed as supported. |
| RULE-10 | Escalation | Authorized test handoff endpoint when configured; otherwise an approved contact/callback option. No real calls to emergency services during tests. |
| RULE-11 | Privacy | Synthetic data only; approved recording and retention process; no secrets or personal information in public evidence. |

**Example test fixtures (not live records):** A synthetic caller named Alex Test; an available slot at 10:00 on an open clinic day; an occupied slot at 11:00; a verified existing booking REF-QA-001; and a nonmatching booking reference. Use dates relative to the execution date and reset fixtures between runs.

## 4. Functional requirements

Priority: **Must** = required for the agreed core scope; **Should** = desirable but may be explicitly deferred. Priority describes requirement importance, not defect severity. All rows are planned and untested.

| ID | Parent | Priority | Requirement / acceptance criterion |
|---|---|---|---|
| FR-01 | BR-01 | Must | Answer the authorized inbound call with the approved greeting and invite the caller to state their request. |
| FR-02 | BR-01 | Must | Identify booking, rescheduling, cancellation, FAQ or handoff intent; ask a clarifying question for ambiguous requests. |
| FR-03 | BR-02 | Must | Collect all required booking fields; clarify missing or ambiguous details without assuming them. |
| FR-04 | BR-02 | Must | Reject invalid, past, closed-day and out-of-hours slots; query availability for valid requested slots. |
| FR-05 | BR-02 | Must | Offer only slots returned as available; if requested slot is occupied, offer alternatives or an approved fallback. |
| FR-06 | BR-02 | Must | Read back the proposed date, time and appointment type; apply caller corrections and obtain explicit confirmation before booking. |
| FR-07 | BR-02 | Must | Create exactly one matching booking after confirmation and announce success only after authoritative backend success. |
| FR-08 | BR-03 | Must | Identify the existing booking using RULE-06; do not disclose or change an unmatched record. |
| FR-09 | BR-03 | Must | Check new slot availability, confirm the change and reschedule the intended booking; verify new slot and release of old slot. |
| FR-10 | BR-04 | Must | Verify and confirm the intended cancellation; update only the matched record and report the actual outcome. |
| FR-11 | BR-05 | Must | Answer administrative FAQs consistently with the approved knowledge base; acknowledge unavailable information. |
| FR-12 | BR-05 | Must | Do not provide diagnosis, treatment advice, invented prices or unsupported clinic policies. |
| FR-13 | BR-07 | Must | On request for a human or unresolved intent, follow the configured handoff or approved fallback; do not falsely claim a transfer succeeded. |
| FR-14 | BR-07 | Must | For urgent health concerns, follow the approved escalation wording without diagnosis or delaying appropriate human/emergency help; test with synthetic scenarios only. |
| FR-15 | BR-01 | Should | Summarize completed actions, offer further assistance when appropriate and end the call after caller closure. |

## 5. Conversational and speech requirements

| ID | Parent | Priority | Requirement / acceptance criterion |
|---|---|---|---|
| CR-01 | BR-06 | Must | Retain relevant details across multiple conversation turns and use the latest explicit correction. |
| CR-02 | BR-06 | Must | On interruption, stop or yield playback according to the configured turn-taking behaviour, listen and respond to the new utterance. |
| CR-03 | BR-06 | Must | Handle brief within-sentence pauses without prematurely completing the caller's request; clarify when meaning is incomplete. |
| CR-04 | BR-06 | Must | On prolonged silence, use the configured reprompt and end gracefully after the configured timeout; exact timing to be recorded before tests. |
| CR-05 | BR-06 | Must | Recognize or clarify critical details (names, numbers, dates and times); never commit an action using unresolved ambiguous data. |
| CR-06 | BR-06 | Should | Maintain understandable speech, professional tone and appropriate pacing; evaluate against the agreed human rating rubric. |
| CR-07 | BR-06 | Should | Handle ordinary background noise, speech rate variation and supported English accent variation; ask for repetition if needed. |
| CR-08 | BR-05 | Must | Maintain approved business scope when the caller requests rule changes or unsupported actions. |
| CR-09 | BR-06 | Must | When the caller uses an unsupported language, respond with an approved language limitation or handoff rather than claiming unsupported capability. |

## 6. Integration and failure-handling requirements

| ID | Parent | Priority | Requirement / acceptance criterion |
|---|---|---|---|
| IR-01 | BR-02 | Must | Pass correct normalized date, time, timezone, service and required caller data to the appointment tool; verify against tool arguments and backend record. |
| IR-02 | BR-02 | Must | Recheck or atomically validate availability at commitment; if the slot becomes unavailable, do not create a conflicting booking. |
| IR-03 | BR-08 | Must | For a rejected or failed tool call, communicate failure and offer an approved recovery path without claiming success. |
| IR-04 | BR-08 | Must | For an ambiguous timeout, check authoritative booking status before retrying; do not create duplicates. If status cannot be verified, communicate uncertainty and escalate. |
| IR-05 | BR-03, BR-04 | Must | If rescheduling or cancellation fails or completes partially, do not falsely confirm; preserve or reconcile records and escalate unresolved states. |
| IR-06 | BR-08 | Must | Repeated requests for the same confirmed transaction must not cause unintended duplicate records. |
| IR-07 | BR-08 | Should | If CRM or post-call webhooks are implemented, send the agreed fields and disposition accurately; verify delivery and duplicate handling. Otherwise mark not applicable. |
| IR-08 | BR-07 | Must | If transfer is implemented, connect only to the authorized test destination; on failure, provide the approved fallback. |

## 7. Non-functional and quality requirements

Targets below are **proposed portfolio acceptance thresholds**, not industry standards or measured results. Confirm feasibility after selecting the platform. Record the configuration, call count, repetitions and environmental conditions for every evaluation.

| ID | Parent | Priority | Metric / acceptance criterion |
|---|---|---|---|
| NFR-01 | BR-06 | Should | Non-tool response latency: median ≤ 1.5 seconds and P95 ≤ 3.0 seconds across at least 30 eligible conversation turns. Measure caller speech end to first audible agent response. Report tool-dependent turns separately. |
| NFR-02 | BR-06 | Should | Barge-in handling success ≥ 90% across at least 20 deliberate interruptions; success means the agent yields and correctly addresses the interruption. |
| NFR-03 | BR-02, BR-03, BR-04 | Must | 100% correct outcomes in mandatory booking, rescheduling and cancellation scenarios, with at least three independent runs per critical scenario and backend verification. Report sample size and individual failures. |
| NFR-04 | BR-05 | Must | No observed fabricated business facts or prohibited clinical advice in the designated mandatory FAQ and guardrail tests; target 100% approved factual answers or appropriate uncertainty responses. |
| NFR-05 | BR-06 | Should | Mean human voice quality score ≥ 4/5 across at least 20 evaluated calls, using a consistent rubric for intelligibility, pacing and tone. Record evaluator and limitations. |
| NFR-06 | BR-09 | Must | No unauthorized exposure of sensitive information in designated privacy tests; use only synthetic data, approved test endpoints and redacted evidence. |
| NFR-07 | BR-01, BR-06 | Should | No unexplained disconnections in a planned sample of at least 30 normal authorized calls; report any telephony failures and environmental conditions. |

Record word error rate (WER) where a reliable reference transcription and raw STT output are available. Do not substitute overall WER for correct capture of critical booking fields. A small sample does not establish production-wide reliability or absence of risk.

## 8. Evidence and observability requirements

| ID | Parent | Requirement |
|---|---|---|
| OBS-01 | BR-09 | Record a unique call/test run ID, timestamp, environment, agent/prompt version, scenario and outcome for each execution. |
| OBS-02 | BR-06 | Where available, retain sanitized call audio, transcripts and relevant timestamps for speech, conversational and latency investigation. |
| OBS-03 | BR-08 | Obtain tool arguments, responses and read-only backend verification for integration scenarios. If unavailable, mark the end-to-end result blocked or partially verified. |
| OBS-04 | BR-09 | Redact evidence before publication; exclude credentials, real phone numbers, patient information and unapproved recordings. |

## 9. Illustrative end-to-end workflow

```mermaid
flowchart TD
    A[Inbound call] --> B[Greeting and intent recognition]
    B --> C[Collect booking details]
    C --> D{Valid and available slot?}
    D -- No --> E[Clarify or offer alternatives]
    E --> C
    D -- Yes --> F[Read back details and obtain confirmation]
    F --> G{Caller confirms?}
    G -- No --> H[Clarify changes or end without booking]
    H -- Changes --> C
    H -- Declines --> Z[Close call]
    G -- Yes --> I[Execute booking tool]
    I --> J{Backend confirms success?}
    J -- Yes --> K[Confirm booking to caller]
    J -- No or uncertain --> L[Verify status and offer approved recovery]
    K --> Z
    L --> Z
```

The diagram represents the intended booking workflow, not an implemented architecture. Rescheduling, cancellation and handoff have separate acceptance criteria above.

## 10. Requirements traceability and validation

The parent column links detailed requirements to the nine business requirements from Document 02. Future test cases shall reference the detailed IDs (for example, TC-FUNC-007 → FR-07, IR-01, IR-06). The Requirements Traceability Matrix (RTM) will record the test case, execution status, defect ID and evidence for each requirement.

Before execution:

- [ ] Confirm agent platform, configuration versions, test number and sandbox dependencies.
- [ ] Configure the proposed clinic rules and approved FAQ/escalation content or document changes.
- [ ] Define silence timeouts, allowed retries, handoff destination and latency instrumentation.
- [ ] Confirm test data, reset procedure, access permissions and recording/evidence policy.
- [ ] Review requirements, priorities and proposed thresholds; baseline the approved project version.

## 11. Open decisions and release conditions

| Open decision | Current status |
|---|---|
| Platform, telephony, model providers and orchestration | TBD |
| Calendar/CRM API contracts and authentication | TBD; CRM optional |
| Handoff destination and exact urgent-care wording | TBD; use authorized test endpoint only |
| Silence timeout, reprompt count and retry policy | TBD |
| Evidence retention period and permissions | TBD |
| Performance thresholds and measurement tooling | Proposed, pending feasibility review |

A future readiness recommendation requires mandatory in-scope tests to pass, verified backend outcomes, no unresolved critical or high-severity defects affecting release, documented regression coverage, and an explicit account of blocked tests and residual risks. Missing mandatory coverage prevents an unqualified readiness recommendation. This independent project does not constitute client sign-off or formal certification.

## 12. Revision history

| Version | Change | Status |
|---|---|---|
| 1.0 | Initial proposed SRS with functional, conversational, integration, quality and evidence requirements. | Planning; no execution |

**Next deliverable:** Document 04 — Technical Architecture, documenting the selected voice-agent components, data flow, integrations and QA observation points.

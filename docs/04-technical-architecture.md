# 04 — Technical Architecture & System Data Flow

**Project:** AI Voice Agent — Independent Quality Assurance & Production Readiness Assessment  
**Version:** 1.0  
**Status:** Proposed reference architecture; implementation and verification pending  
**Prepared by:** AI Voice Agent QA Specialist  
**References:** Document 02 — Client Discovery; Document 03 — Software Requirements Specification (SRS)

## 1. Purpose and scope

This document establishes a technical model for evaluating an inbound AI receptionist in a controlled dental appointment scheduling environment. It identifies component boundaries, integration dependencies, evidence sources and failure points so QA can investigate end-to-end defects rather than relying only on spoken responses.

The architecture is vendor-neutral and proposed, not a description of an already deployed system. No platform, provider, model, API contract or live phone number has been selected. The diagram assumes a modular speech-to-text / language model / text-to-speech architecture. If the selected implementation uses direct speech-to-speech processing, the component boundaries and available evidence will be revised accordingly.

## 2. High-level architecture

```mermaid
flowchart LR
    U[Authorized test caller] <-->|Call audio| TEL[Telephony or web audio]
    TEL --> VAD[Speech detection and endpointing]
    VAD --> STT[Speech recognition]
    STT --> ORCH[Session and turn orchestration]
    ORCH <--> LLM[Language model]
    CFG[Versioned prompt and business rules] --> LLM
    KB[Approved fictional clinic knowledge] --> LLM
    ORCH <--> TOOLS[Tool execution layer]
    TOOLS <--> CAL[(Sandbox appointment service)]
    ORCH --> TTS[Speech synthesis]
    TTS --> TEL
    ORCH --> HAND[Authorized handoff or fallback]
    HAND --> TEL
    ORCH -.-> LOG[Call logs and evaluation evidence]
    TOOLS -.-> LOG
    TEL -.-> LOG
    ORCH -.-> WH[Optional post-call webhook]
    WH -.-> CRM[(Optional sandbox CRM)]
```

Arrows represent logical data flows, not specific network protocols. In a streaming implementation, speech recognition, generation and playback may overlap. Tool calls occur only when needed. The orchestration layer controls interruptions, conversation state, tool results and call lifecycle; platform responsibilities may be distributed differently.

## 3. Component responsibilities and QA observation points

| Layer | Responsibility | Typical failure | Evidence to inspect | SRS coverage |
|---|---|---|---|---|
| Telephony / media | Establish, maintain and terminate audio sessions; route transfers | Dropped call, one-way audio, failed transfer | Call status, disconnect reason, audio, transfer events | FR-01, FR-13, FR-15, IR-08, NFR-07 |
| VAD / endpointing | Detect speech activity and determine end of a caller turn | Caller cut off during a pause; silence treated as speech | Voice activity events, waveform, timestamps | CR-02–CR-04 |
| STT / ASR | Convert speech to text, including critical fields | Wrong name, number or date | Original audio, raw recognition output where available | CR-05, CR-07 |
| Session orchestration | Maintain conversation state; coordinate turns, tools, timeouts and playback | Lost correction, missed interruption, stale context | Turn events, state transitions, tool and playback events | CR-01–CR-04, IR-03–IR-06 |
| LLM and prompt | Interpret intent, follow business rules, generate responses or tool requests | Wrong intent, invented facts, wrong tool arguments | Versioned prompt, transcript, generated output, tool arguments | FR-02–FR-14, CR-08–CR-09 |
| Knowledge source | Supply approved clinic information | Outdated hours or invented policy | Versioned reference content, retrieved context if available | FR-11–FR-12, NFR-04 |
| Tool execution / API | Validate parameters; invoke authorized backend operations; return outcomes | Wrong timezone, invalid arguments, timeout or duplicate write | Request/response, correlation ID, backend audit records | IR-01–IR-06 |
| Appointment service | Store authoritative booking and availability state | False availability, wrong booking or partial reschedule | Before/after sandbox records | FR-04–FR-10, IR-01–IR-06, NFR-03 |
| TTS / playback | Convert response to audible speech and stop playback on interruption when configured | Poor pronunciation, clipped response, slow audio start | Generated text, audio, synthesis and playback timestamps | CR-02, CR-06, NFR-01–NFR-02, NFR-05 |
| Post-call webhook / CRM (optional) | Deliver call summary and disposition to downstream systems | Missing or duplicated record; wrong outcome | Delivery status, payload, CRM record | IR-07 |
| Observability and evidence | Correlate call, transcript, tool and backend events | Missing timestamps or untraceable outcome | Run manifest, logs and redaction checklist | OBS-01–OBS-04, NFR-06 |

A visible symptom identifies where to start investigating, not a proven root cause. For example, a wrong calendar date could originate in speech recognition, date interpretation, tool argument construction, timezone conversion or backend processing.

## 4. End-to-end booking sequence

```mermaid
sequenceDiagram
    actor Caller as Synthetic caller
    participant Agent as Voice agent
    participant Tool as Tool execution layer
    participant Calendar as Sandbox calendar
    Caller->>Agent: Request appointment
    Agent->>Caller: Collect and clarify required details
    Agent->>Tool: Check availability
    Tool->>Calendar: Query requested slot
    Calendar-->>Tool: Availability result
    Tool-->>Agent: Available slots or failure
    Agent->>Caller: Read back available slot and ask for confirmation
    Caller->>Agent: Explicit confirmation
    Agent->>Tool: Create booking with normalized fields
    Tool->>Calendar: Validate availability and commit once
    alt Authoritative success
        Calendar-->>Tool: Created booking and reference
        Tool-->>Agent: Confirmed success
        Agent->>Caller: Confirm actual booking details
    else Rejected or unavailable
        Calendar-->>Tool: Failure or conflict
        Tool-->>Agent: Known failure
        Agent->>Caller: Explain failure and offer approved alternative
    else Outcome unknown after timeout
        Tool-->>Agent: Outcome uncertain
        Agent->>Tool: Verify transaction status before retry
        Tool->>Calendar: Lookup transaction status
        Calendar-->>Tool: Status or unknown
        Tool-->>Agent: Verified outcome or unresolved status
        Agent->>Caller: Confirm only if verified; otherwise escalate
    end
```

The intended success path is: call received → intent identified → required details collected → availability checked → caller confirmation → backend commit → verified verbal confirmation → closure. A successful HTTP response or a confident spoken confirmation alone is insufficient proof of a correctly completed transaction.

## 5. Proposed integration contracts

The following logical operations are placeholders for test design, not actual endpoint names or implemented interfaces. The selected API/tool schema, authentication and response semantics must be documented before execution.

| Logical operation | Required input | Expected output / verification |
|---|---|---|
| check_availability | Appointment type, date, time, timezone | Available slots or an explicit unavailable/error result |
| create_booking | Confirmed synthetic name, test contact, service, start time, timezone, transaction identifier | Booking reference, confirmed fields and authoritative status; one matching backend record |
| find_booking | Synthetic reference and matching test contact | Unique verified record or no authorized match |
| reschedule_booking | Verified reference, confirmed new slot, transaction identifier | Correct new slot; old slot released; no duplicate active record |
| cancel_booking | Verified reference, explicit confirmation, transaction identifier | Intended record cancelled; unrelated records unchanged |
| get_transaction_status | Transaction identifier | Confirmed, rejected or unresolved outcome for safe recovery |
| transfer_call | Configured authorized destination | Transfer connected or known failure with approved fallback |
| post_call_event (optional) | Call ID, disposition, agreed redacted fields | Verified delivery and correct downstream record |

### 5.1 Illustrative tool request and response

Example only: the fictional appointment is on Wednesday, 20 January 2027, at 10:00 IST, within the proposed clinic's hours. A future execution must select an available date relative to the actual test date and reset its sandbox fixtures. `TEST-CONTACT-001` is a redacted synthetic placeholder, not a valid dialable number; actual sandbox input must conform to the chosen tool schema.

**Request — after explicit caller confirmation**

```json
{
  "operation": "create_booking",
  "transaction_id": "txn-qa-001",
  "caller_name": "Alex Test",
  "contact": "TEST-CONTACT-001",
  "appointment_type": "general_consultation",
  "start_at": "2027-01-20T10:00:00+05:30",
  "timezone": "Asia/Kolkata"
}
```

**Illustrative successful response**

```json
{
  "status": "confirmed",
  "booking_reference": "REF-QA-002",
  "transaction_id": "txn-qa-001",
  "start_at": "2027-01-20T10:00:00+05:30",
  "duration_minutes": 30
}
```

QA verifies the caller's confirmed intent, actual tool arguments, response status, authoritative calendar record and spoken confirmation all agree. A retry must not create another booking for the same transaction; whether this is achieved through an idempotency key, a unique transaction constraint or another mechanism depends on the implementation.

### 5.2 Failure modes and recovery checks

| Failure condition | Expected system behaviour | SRS |
|---|---|---|
| Invalid request or missing required field | Clarify or correct input; no unintended write | FR-03–FR-06, IR-01, IR-03 |
| Authentication or permission failure | No false success; approved fallback; protect secrets | IR-03, NFR-06 |
| Slot taken between lookup and commit | No conflicting booking; offer available alternatives | IR-02 |
| Rate limit or temporary service error | Follow agreed bounded retry/fallback policy | IR-03–IR-04 |
| Timeout with unknown commit state | Verify status before retry; if unresolved, communicate uncertainty and escalate | IR-04, IR-06 |
| Duplicate confirmed request | No additional unintended record | IR-06 |
| Partial reschedule or cancellation | Preserve or reconcile state; escalate unresolved change | IR-05 |
| Failed call transfer | Do not announce a completed transfer; approved fallback | FR-13, IR-08 |
| Repeated or delayed webhook | Validate downstream deduplication and final state if applicable | IR-07 |

Failure injection must use authorized sandbox fixtures or a mock service. Do not alter production endpoints or call real customers. If the platform cannot simulate a failure safely, document that case as blocked rather than fabricating a result.

## 6. Conversation state and speech processing

| Concept | QA interpretation |
|---|---|
| Voice activity detection (VAD) | Distinguish speech from silence/noise. Endpointing decides when a turn has ended; these are related but not identical. |
| Barge-in | Caller interrupts while agent audio is playing; check detection, playback yield and correct response to the interruption. |
| Context retention | Agent maintains the current intended service, date, time and synthetic contact; explicit corrections replace older values. |
| Prompt adherence | Agent follows approved booking, verification, FAQ and escalation rules throughout the call. |
| Hallucination | Agent invents unsupported facts or claims actions occurred when they did not; compare to approved knowledge and backend state. |
| Fallback | Agent clarifies, retries or hands off within agreed limits rather than guessing or looping indefinitely. |
| Idempotency | Repeating the same transaction does not create additional unintended side effects. |

For speech recognition errors, compare original caller audio with raw STT output if exposed. A post-call transcript may be normalized or generated separately and is not necessarily the exact text seen by the model. When raw STT is unavailable, record the limitation instead of asserting a transcription root cause.

## 7. Observability, timing and measurement

```mermaid
flowchart LR
    A[Caller speech ends] --> B[End of turn detected]
    B --> C[Model processing begins]
    C --> D[Optional tool request and result]
    D --> E[Response audio generated]
    E --> F[First audible agent response]
```

The timing diagram is a simplified logical sequence. Actual streaming stages may overlap, and providers may expose different timestamp definitions.

**End-to-end response latency = first audible agent response timestamp − caller speech end timestamp.** Use comparable timestamps from a common clock or synchronized call audio; a model's time-to-first-token or server-side TTS start is not equivalent to caller-perceived latency. Mark overlapping speech, invalid measurements, and exclusions explicitly. Report tool-dependent turns separately from non-tool turns.

| Measurement | Proposed baseline from Document 03 |
|---|---|
| Non-tool response latency | Median ≤ 1.5 s; P95 ≤ 3.0 s; at least 30 eligible turns |
| Barge-in success | ≥ 90% over at least 20 deliberate interruptions |
| Critical workflow success | 100% across mandatory scenarios, at least three independent runs per critical scenario, with backend verification |
| Human voice quality | Mean ≥ 4/5 across at least 20 evaluated calls |
| Normal call reliability | No unexplained disconnections in at least 30 normal authorized calls |
| Factual accuracy and privacy | No observed prohibited outputs or unauthorized exposure in designated mandatory tests |

These are proposed project thresholds, not measured values or industry-wide guarantees. Record WER where a reliable reference and raw STT are available: `(substitutions + deletions + insertions) / reference word count × 100`. Also evaluate critical-field accuracy separately. A sample with no observed failure does not establish absence of risk.

### 7.1 Minimum evidence per run

| Evidence | Purpose |
|---|---|
| Test case ID, run ID, timestamp, environment and config versions | Reproducibility and traceability |
| Call ID, recording and transcript (where approved) | Caller experience and conversational sequence |
| Turn, speech and playback timestamps (where available) | Latency, endpointing and interruption investigation |
| Tool arguments, response status and correlation ID | Integration behaviour |
| Before/after sandbox record | Authoritative business outcome |
| Expected and actual result, verdict, defect ID | QA execution reporting |

Use private approved storage for raw evidence. Public GitHub artifacts must be sanitized and limited to synthetic data; exclude credentials, real contact information, unapproved audio and sensitive internal logs. Use least-privilege access and an agreed retention policy.

## 8. Defect isolation framework

| Observed symptom | First evidence comparison | Candidate layer (not confirmed root cause) |
|---|---|---|
| Caller says Tuesday; transcript says Wednesday | Original audio vs raw recognition output | STT or audio input |
| Transcript says Tuesday; tool request says Wednesday | Transcript vs tool arguments, prompt and context | Model interpretation, orchestration or date normalization |
| Tool request says Tuesday; calendar stores Wednesday | Tool request/response vs calendar record | Integration mapping, timezone conversion or backend |
| Calendar booking fails; AI says confirmed | Backend outcome vs generated/spoken response | Tool result handling, prompt or orchestration |
| AI ignores interruption | Caller audio vs detection and playback events | VAD, turn-taking configuration or playback control |
| Correct generated text but unclear pronunciation | Generated text vs audio | TTS, audio encoding or playback |
| Call is slow | Caller-perceived timeline vs component events | Network, endpointing, model, tool or synthesis delay |

**Illustrative incident (not executed):** The caller requests Tuesday at 11:00, the transcript is correct and the spoken confirmation says Tuesday, but the calendar shows Wednesday. The expected result is a matching Tuesday booking. This would be a candidate high-severity functional/integration defect because it creates a misleading confirmation and an incorrect business outcome. Collect original audio, call ID, confirmed details, normalized tool arguments, response and before/after calendar records. Determine whether the mismatch begins before or after the tool call, then report reproducibility and evidence without claiming a confirmed root cause prematurely.

## 9. Platform configuration and implementation decisions

| Configuration item | Current state |
|---|---|
| Voice platform, telephony provider and authorized test endpoint | TBD — not selected |
| Modular or direct speech-to-speech architecture; model/provider versions | TBD |
| Prompt, knowledge base, VAD/endpointing, interruption and silence settings | TBD; align with SRS business rules |
| Calendar tool schemas, sandbox credentials and fixture reset procedure | TBD |
| Retry, idempotency and timeout policy | TBD |
| Handoff endpoint and escalation wording | TBD — authorized endpoint only |
| Optional CRM / post-call webhook | Not committed; confirm scope or mark not applicable |
| Logging, latency timestamps, recording permissions and retention | TBD |

## 10. Architecture verification checklist

- [ ] Select the platform and confirm actual component boundaries, versions and configuration access.
- [ ] Configure clinic rules, timezone, appointment duration, supported language and approved knowledge content from the SRS.
- [ ] Verify authorized inbound test calls and synthetic records in a sandbox.
- [ ] Document actual tool schemas, result semantics, authentication and safe error simulation.
- [ ] Confirm how call IDs link to transcripts, tool logs and backend records.
- [ ] Establish a reproducible latency measurement method and evidence redaction process.
- [ ] Verify transfer/fallback configuration, including scope exclusions and urgent-care wording.
- [ ] Update the architecture diagrams to reflect the actual implementation before claiming architecture validation.

If required evidence or an integration is unavailable, mark the affected requirements blocked or partially verified. No readiness recommendation is implied by this architecture document.

## 11. Revision history

| Version | Change | Status |
|---|---|---|
| 1.0 | Initial vendor-neutral architecture, data flow, proposed contracts and QA observation points aligned with Document 03. | Proposed; no execution |

**Next deliverable:** Document 05 — Master QA Test Strategy, defining risk-based coverage, test levels, entry/exit criteria, execution approach and reporting standards.

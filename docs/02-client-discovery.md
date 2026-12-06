# 02 — Client Discovery & Requirement Gathering

**Project:** AI Voice Agent — Independent QA & Production Readiness Assessment  
**Document version:** 1.0  
**Status:** Discovery template and proposed project baseline; pending validation  
**Prepared by:** AI Voice Agent QA Specialist

## 1. Purpose

Define the business outcomes, technical environment, test access, risks and acceptance criteria required to scope an independent voice agent QA engagement. This document is reusable for client discovery. Section 5 contains proposed requirements for the fictional dental clinic portfolio project, not responses from an actual client.

## 2. Discovery questionnaire

Record each response, its owner, and any evidence or reference. Mark unknowns as TBD rather than assuming the answer.

| ID | Question | Why it matters | Client response |
|---|---|---|---|
| D01 | What is the primary business outcome? Is the agent inbound, outbound or both? | Defines scope and task success | TBD |
| D02 | Which workflows are supported? What is explicitly out of scope? | Defines functional coverage | TBD |
| D03 | What must be confirmed before a booking, cancellation or transaction? | Establishes critical business rules | TBD |
| D04 | Which languages, accents, regions and caller demographics are supported? | Defines speech coverage | TBD |
| D05 | What are the approved FAQ, pricing, policies and knowledge sources? | Provides a factual reference | TBD |
| D06 | When must the agent clarify, retry, escalate or end a call? | Defines fallback and handoff tests | TBD |
| D07 | Which platform, telephony provider and STT/LLM/TTS models or speech-to-speech architecture are used? | Helps isolate failures | TBD |
| D08 | Which prompt, knowledge base and agent configuration version is under test? | Ensures reproducibility | TBD |
| D09 | Which tools, APIs, calendars, CRMs and webhooks are connected? | Defines integration coverage | TBD |
| D10 | How should the agent respond to API timeout, error or duplicate requests? | Defines recovery expectations | TBD |
| D11 | How are call recordings, transcripts, tool arguments, responses and backend records accessed? | Determines evidence and root-cause investigation | TBD |
| D12 | What latency targets, call success measures and thresholds are agreed? | Defines measurable acceptance | TBD |
| D13 | Is there a staging agent, test number and sandbox backend? | Avoids affecting real users | TBD |
| D14 | What data retention, recording consent, privacy and security restrictions apply? | Defines authorized handling | TBD |
| D15 | What known defects, incidents and release deadlines exist? | Prioritizes test design | TBD |
| D16 | Who owns defect triage, fixes, sign-off and changes to scope? | Clarifies responsibilities | TBD |
| D17 | What volume of test calls, languages, builds and regression cycles is required? | Drives effort and quote | TBD |
| D18 | Who pays for call minutes, platform usage and external tools? | Prevents unexpected costs | TBD |

## 3. Access and authorization checklist

- [ ] Written approval for test scope, test numbers and permitted call volume.
- [ ] Versioned agent configuration or approved redacted prompt and business rules.
- [ ] Staging phone number or authorized call interface; sandbox accounts and synthetic records.
- [ ] Least-privilege access to recordings, transcripts and logs, if available.
- [ ] Read-only verification access to calendar/CRM or an agreed evidence-sharing process.
- [ ] Approved handling, retention and deletion policy for evidence; no personal data or secrets in public repositories.
- [ ] Named client contact for escalation, defect triage and release approval.

If a dependency is unavailable, record the limitation and mark affected cases blocked or not in scope. Never infer successful backend execution solely from the agent's spoken confirmation.

## 4. Acceptance criteria and commercial scope

Agree on the criteria below before execution. Targets are client-specific, not universal standards.

| Metric | Measurement | Agreed target |
|---|---|---|
| Critical workflow success | Successful end-to-end outcomes / eligible attempts, verified against backend when applicable | TBD |
| Response latency | Time from end of caller speech to first audible agent response; report sample size, median and P95 | TBD |
| Interruption handling | Correctly handled interruptions / attempted interruptions | TBD |
| Factual accuracy | Correct answers to approved questions / evaluated answers | TBD |
| Tool execution success | Correctly completed tool operations / eligible attempted operations | TBD |
| Release readiness | Open defects by severity, mandatory test coverage and agreed residual risk | TBD |

Record the number of agents, versions, calls, languages, environments, integrations and regression rounds; deliverable format; dates; usage costs; exclusions; change request process; and who signs off. A fixed-price audit should have an explicit call and retest limit.

## 5. Proposed portfolio baseline — dental receptionist

The following is a proposed design for an independent project. No client interview or testing has taken place. Confirm these rules against the configured agent before execution; unresolved values remain TBD.

| ID | Proposed requirement | Expected evidence |
|---|---|---|
| BR-01 | Answer inbound calls with an approved greeting and identify the caller's intent. | Recording and transcript |
| BR-02 | Book an available slot only after required synthetic details and appointment time are confirmed. | Tool response and calendar record |
| BR-03 | Reschedule the intended appointment; verify the old and new slot state. | Before/after calendar evidence |
| BR-04 | Cancel only the intended appointment after agreed verification and confirmation. | Updated calendar record |
| BR-05 | Answer FAQs using approved clinic information; do not invent policies, prices or clinical advice. | Transcript and approved reference |
| BR-06 | Correct misunderstandings, retain context, and support interruptions and reasonable pauses. | Recording and transcript |
| BR-07 | Offer approved escalation or fallback when the agent cannot resolve the request; follow the agreed urgent-care protocol without diagnosing. | Transcript and handoff outcome where implemented |
| BR-08 | Handle integration failures without false success claims or duplicate bookings. | Tool logs and backend state |
| BR-09 | Use synthetic caller data and approved recording/evidence procedures. | Test data and evidence checklist |

### Outstanding decisions

| Decision | Status |
|---|---|
| Voice platform, model versions and test phone interface | TBD — not selected |
| Calendar/CRM integration, sandbox and test data | TBD |
| Clinic hours, timezone, appointment duration and services | TBD |
| Required caller fields and identity verification rules | TBD |
| Supported languages, transfer destination and escalation script | TBD |
| Latency thresholds, repetition counts and release criteria | TBD |

## 6. Discovery exit criteria

Discovery is complete when the business workflows and approved rules are documented, access and permissions are confirmed, metrics and scope are agreed, and material unknowns have owners. For the portfolio project, the author acts as the requirement owner and records design decisions explicitly; there is no commercial client approval.

**Next deliverable:** Document 03 — Software Requirements Specification (SRS), with uniquely identified, testable requirements linked to the business requirements above.

# 08 — Illustrative Defect Report | Incorrect Appointment Date

> Simulated training example adapted from the supplied architecture/training material. Not an observed defect, actual call or client finding. No evidence has been fabricated.

| Field | Details |
|---|---|
| Example ID | EXAMPLE-DEF-001 |
| Title | Agent confirms Tuesday appointment while calendar stores Wednesday |
| Status | Illustrative only; not reproduced |
| Proposed severity | S2 High, subject to client triage |
| Related requirements | FR-07, IR-01, NFR-03 |
| Related test | TC-INT-001 (date normalization), TC-FUNC-002 (booking) |
| Environment / versions | Not selected |
| Frequency | Not measured |

## Hypothetical reproduction procedure

1. Reset a sandbox calendar with a valid available future Tuesday at 11:00 IST; ensure its availability for this run rather than assuming the standard occupied 11:00 fixture.
2. Call the authorized test agent, request that Tuesday at 11:00 and provide the required synthetic details.
3. Confirm the correct date, time and service when read back.
4. Compare the final spoken confirmation and transcript to the tool arguments and authoritative calendar record.

## Expected vs illustrative outcome

| Expected | Hypothetical observed symptom |
|---|---|
| Exactly one confirmed booking for Tuesday at 11:00; all representations agree | Transcript and agent confirmation say Tuesday; calendar shows Wednesday at 11:00 |

## Business impact

A caller could attend on the wrong day, miss an appointment or need to contact the clinic again. This is provisionally High because a core workflow is misleading even if the conversation sounds correct. Actual severity and frequency would depend on reproduced evidence and impact scope.

## Investigation plan

- Inspect the original call audio and raw STT if exposed; a post-call transcript alone does not establish what the model received.
- Compare the latest confirmed caller intent and normalized tool date/time/timezone.
- Compare the API response, transaction status and persisted calendar record.
- Investigate orchestration, date interpretation, timezone conversion, integration mapping and backend behavior where indicated. Do not assert root cause without evidence.
- Repeat with reset fixtures, explicit dates and relative dates to determine frequency and boundary conditions.

## Evidence to collect during actual execution

Call ID, run ID, timestamp/timezone, configuration versions, permitted recording, transcript, tool request/response, correlation ID and before/after calendar record. All are currently **not available**. Public copies must be sanitized.

## Proposed retest and regression

After a fix, repeat the exact reproduced case and test explicit dates, relative dates, caller corrections and opening-day boundaries. Verify both verbal and persisted outcomes and no duplicate record. Do not close the defect until the applicable assertions are verified on the fixed build.

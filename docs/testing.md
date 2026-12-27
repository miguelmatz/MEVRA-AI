# Testing and evidence plan

**Status:** Proposed validation matrix. No cases in this document are presented as passed. Use synthetic test accounts and records, not real customer information. Capture the date, version, test input, expected result, actual result, elapsed time, pass/fail and redacted evidence for each completed test.

## Instagram assistant and booking

| ID | Scenario | Expected outcome | Status |
|---|---|---|---|
| IG-01 | Spanish and English business questions | Useful reply in the user's language, no invented claims | Not run |
| IG-02 | BOOK / AGENDAR | Available weekday date choices | Not run |
| IG-03 | Select a busy or past slot | Slot excluded or rejected | Not run |
| IG-04 | Select a valid slot | PENDING entry created; no event yet | Not run |
| IG-05 | Invalid email | Validation prompt; no booking | Not run |
| IG-06 | Confirm valid complete details | Availability rechecked, event created once, status CONFIRMED | Not run |
| IG-07 | Slot becomes busy before confirmation | No conflicting event created; status EXPIRED | Not run |
| IG-08 | Cancel pending request | Status CANCELLED, no event | Not run |
| IG-09 | Duplicate delivery or simultaneous requests | No duplicate booking; concurrency risk must be validated | Not run |
| IG-10 | Missing permissions or upstream failure | Controlled error handling; never report false confirmation | Not run |

## Internship discovery and analysis

| ID | Scenario | Expected outcome | Status |
|---|---|---|---|
| INT-01 | Fixture from each public board | Job metadata normalized | Not run |
| INT-02 | Duplicate posting URL | One job record | Not run |
| INT-03 | Non-US or graduate-only posting | Excluded from eligible view or explicitly flagged | Not run |
| INT-04 | Unknown remote location | Not assumed to be US eligible | Not run |
| INT-05 | Missing job description | No unsupported AI evaluation | Not run |
| INT-06 | Invalid model response | Output rejected or handled visibly | Not run |
| INT-07 | Same analysis input | Cached response reused | Not run |
| INT-08 | Manual submission tracker | Records confirmed manual submissions only; enforces 50 per day | Not run |
| INT-09 | Temporary API or source failure | Error surfaced; no false success | Not run |

## Voice AI receptionist

The developer reports that phone-call functionality worked. The following cases are new controlled tests to substantiate and extend that milestone; no individual test has been marked as passed without a preserved execution record.

| ID | Scenario | Expected outcome | Status |
|---|---|---|---|
| VOICE-01 | Establish and end a test phone call | Call session connects and closes; log available | Evidence pending |
| VOICE-02 | Ask a supported business question | Understandable, accurate spoken response | Not run |
| VOICE-03 | Ask in Spanish or English | Appropriate language handling, where supported | Not run |
| VOICE-04 | Interrupt an agent response | Turn handling remains usable; capture behavior | Not run |
| VOICE-05 | Request an appointment | Request captured and validated; no false confirmation | Not run |
| VOICE-06 | Trigger a failed scheduling/tool request | Honest failure or controlled fallback | Not run |
| VOICE-07 | End the call mid-task | Session closes without unintended booking or duplicate action | Not run |
| VOICE-08 | Test background noise or silence | Clarification or safe timeout; no fabricated input | Not run |

## Recommended measures

| Measure | Calculation / definition |
|---|---|
| Test pass rate | Passed valid test cases / total executed valid test cases × 100 |
| Answer quality | Correct responses / independently reviewed synthetic queries × 100; define rubric before testing |
| Booking success rate | Correct confirmed bookings / attempted valid booking requests × 100 |
| Duplicate booking count | Number of duplicate events created in duplicate/concurrent-delivery tests |
| Call completion rate | Completed valid test call sessions / attempted valid test calls × 100; document what qualifies as completion |
| Voice response latency | Time from end of caller utterance to first audible agent response; report median, p95, sample size and test environment |
| Response latency | End-to-end time from accepted message to sent response; report median, p95 and sample size |
| Agent fit quality | Compare source-backed match/gap claims against a manually reviewed posting/resume pair; no invented experience |
| Integration inventory | List provider, endpoint purpose, workflow, verification date and test evidence for each API |
| Runtime evidence | Redacted logs and screenshots with version, timestamp and pass/fail status |

Start with a small reproducible set; increase to 100 synthetic conversations when practical. Report the actual sample size, failures and environment. Do not claim uptime, production throughput, speed improvements or accuracy without measurements and a meaningful baseline.

## CSV recording template

Use `test-results-template.csv` in this folder. The template deliberately contains no fake results.

## Evidence checklist

- Sanitized exports for remaining business agents and workflows.
- Redacted screenshots showing actual execution and outcome.
- Test fixtures and expected answers.
- Confirmation of API provider names and distinct integrations.
- Demo video showing test data, not customer identifiers or access tokens.
- Current Meta app review status and granted permissions before making deployment claims.

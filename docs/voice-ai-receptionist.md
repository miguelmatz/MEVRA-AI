# MEVRA AI — Voice AI Receptionist

**Author:** Miguel Martinez Aguirre  
**Type:** Conversational AI / Voice Automation  
**Maturity:** Functional calling prototype, reported by the developer; production readiness not established.

## Executive summary

The Voice AI Receptionist extends MEVRA AI's business automation concept from chat to phone calls. The developer reports successfully making the agent work with telephone calls, establishing an initial voice-interaction milestone. The business objective is to answer routine inquiries and eventually integrate verified scheduling and reservation actions.

This case study separates the working milestone reported by the developer from the proposed architecture and features still requiring evidence. It does not claim that a particular telephony platform, speech model, deployment, or booking integration is already working.

## Problem and technical objective

A customer may call a service business outside peak staffing hours or when employees are busy. A conversational assistant could receive a call, capture the caller's request, provide appropriate information and route a scheduling request to a confirmed business workflow. A safe implementation must avoid false confirmations, protect personal information and provide a controlled fallback when a dependency fails.

## Milestone and scope

| Milestone | Current documentation |
| --- | --- |
| Make the voice agent work with phone calls | Developer reports success |
| Demonstrate a successful end-to-end business inquiry | Verification pending; capture a redacted test |
| Verify spoken appointment or reservation requests | Verification pending |
| Create an appointment only after explicit confirmation and an authoritative tool result | Design requirement; not yet verified |
| Measure voice responsiveness, reliability and user experience | Pending representative tests |
| Production readiness | Not established |

## Reference architecture (conceptual, not recovered implementation)

```mermaid
flowchart TD
  A[Caller / phone network] <--> B[Telephony interface]
  B <--> C[Speech or realtime voice interface]
  C <--> D[Conversational AI agent]
  D --> E{Request type}
  E -->|Business inquiry| F[Approved business information]
  E -->|Booking request| G[Validated scheduling workflow]
  E -->|Uncertain or unsupported| H[Fallback / human handoff]
  F --> I[Compose grounded response]
  G --> J{Authoritative tool result}
  J -->|Confirmed| I
  J -->|Failed or unavailable| H
  H --> I
  I --> C
```

The diagram expresses design responsibilities, not a claim about the vendor or exact software implemented. In particular, speech-to-text, text-to-speech and native realtime audio are alternative technical approaches; the recovered evidence does not identify which one was used.

## Engineering considerations

- **Natural conversation:** establish the business scope, keep responses concise, handle clarification and avoid invented prices or policies.
- **Call reliability:** handle timeouts, dropped calls and dependency failures without misreporting a completed action.
- **Real-time behavior:** measure time to first audible response and turn-to-turn response latency; test interruptions and background noise.
- **Transactional integrity:** validate availability, collect only necessary data, require confirmation and avoid duplicate reservations.
- **Privacy:** use consent and appropriate retention for any recording or transcript, redact logs, and keep access tokens and customer details out of GitHub.
- **Integrations:** identify the actual telephony interface, voice model and business tools from current source/configuration before naming them as used technologies.

## Portfolio evidence to capture

1. A short demonstration using a test number and fictional customer details: initiate a call, show the agent responding, and end the call.
2. A redacted screenshot of the corresponding completed call/session log.
3. A sanitized export or source showing the voice provider, model, call event handling and relevant integration points.
4. A dated test record with the outcome and measured latency, if measurable.
5. A second demonstration of a reservation request only when the full workflow has been verified; distinguish a simulated tool response from a real booking.

Do not publish phone numbers, tokens, private account IDs, raw personal recordings or actual customer information.

## Interview-ready project explanation

> I extended MEVRA AI from text-based business automation to voice interaction by developing a phone-call-capable AI agent prototype. I reached working call functionality and am continuing to validate reliability, conversation quality and business workflow integrations. The next engineering milestone is a reproducible, end-to-end scheduling demonstration with measured performance.

This summary reflects the developer-reported functional call milestone. Update it with the exact vendor, implementation details and verified performance only after gathering evidence.

## Test plan

Use the voice test cases in [testing.md](testing.md) and record actual results in [test-results-template.csv](test-results-template.csv). A working call is a meaningful milestone, but a single reported milestone does not establish call completion rate, response accuracy, latency or production uptime.

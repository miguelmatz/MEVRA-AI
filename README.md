# MEVRA AI — Agent Portfolio

AI and automation engineering portfolio: conversational messaging, appointment scheduling, voice calling, and internship discovery.

**Author:** Miguel Martinez Aguirre  
**Project status:** Functional prototypes and ongoing development. Production validation is pending.  
**Documentation scope:** Source review of recoverable artifacts; not a live deployment or independent runtime benchmark.

## Overview

MEVRA AI explores how language models, workflow automation, API integrations and deterministic business rules can reduce repetitive tasks. The project includes an Instagram assistant and discovery-call booking workflow, a local internship discovery and analysis application, and a Voice AI receptionist prototype. The first two implementations were inspected in archived source artifacts. The developer also reports successfully getting the voice agent to work with phone calls; the voice source and call logs have not yet been independently reviewed.

The author reports developing 3 AI agents, 4 automation workflows and integrating 5 APIs, with 4 test conversations and 25+ development hours. These portfolio-level figures are self-reported; the recovered sources do not identify all three agents or all five integrations, and no execution logs were available. They should not be represented as independently verified runtime metrics.

## Project at a glance

| Project | Engineering focus | Evidence / maturity |
| --- | --- | --- |
| Instagram DM & Booking Assistant | AI conversation, webhooks, persistent state, calendar integration | Archived workflow inspected; inactive importable draft |
| Voice AI Receptionist | Conversational voice interface for phone calls and business support | Successful calling functionality reported by developer; production validation pending |
| Internship Discovery Agent | Public API ingestion, rules-based filtering, local AI analysis, dashboard | Archived Python code inspected; live performance not re-tested |

## 1. MEVRA AI — Instagram DM and Booking Assistant

**Status:** Importable n8n draft (inactive in the recovered export). Instagram App Review pending in the available project evidence.  
**Source:** `MEVRA_AI_Instagram_Booking_n8n.json`

### Problem

Service businesses need fast, consistent responses to inquiries and a way to schedule appointments without repeatedly exchanging messages about availability.

### Solution

A bilingual Instagram DM assistant answers general inquiries and routes booking requests into a deterministic Google Calendar scheduling flow. The language model does not control final appointment creation.

### Technology stack

- n8n workflow orchestration
- JavaScript code nodes and webhooks
- OpenAI `gpt-4o-mini` chat model
- Instagram Graph API (webhook and outbound message interface)
- Google Calendar availability and event creation
- n8n Data Table for persistent booking state
- Conversation memory isolated by sender ID, with a context window length of 10 configured in the export

### Architecture

```mermaid
flowchart TD
  A[Instagram DM] --> B[n8n POST webhook]
  B --> C[Extract and classify message]
  C --> D{Booking request or pending booking?}
  D -->|General inquiry| E[OpenAI assistant]
  M[Sender-scoped memory] --> E
  E --> F[Format reply]
  D -->|Booking| G[Select date and time]
  G --> H[Google Calendar free/busy]
  H --> I[Store pending selection in Data Table]
  I --> J[Collect name, business and email]
  J --> K{Explicit confirmation?}
  K -->|Cancel| L[Mark cancelled]
  K -->|Confirm| N[Recheck calendar]
  N --> O{Still available?}
  O -->|Yes| P[Create event and mark confirmed]
  O -->|No| Q[Mark expired and offer another slot]
  F --> R[Instagram message response]
  L --> R
  P --> R
  Q --> R
```

The export includes a separate GET webhook verification branch. It defines 43 nodes, including two documentation notes; this count describes the recovered workflow, not successful executions.

### Functional details

| Capability | Source-backed design |
| --- | --- |
| General questions | Short English or Spanish responses about MEVRA AI services. |
| Booking trigger | Detects booking-related terms, including BOOK and AGENDAR. |
| Availability | Weekdays, 10:00–18:00, America/Denver, in 30-minute slots; excludes busy and past times. |
| Time selection | Displays available choices with pagination. |
| State | Stores sender ID, selected start/end, language, customer name, business name, email and booking status. |
| Confirmation | Collects required details and requests explicit confirmation before creating a calendar event. |
| Conflict avoidance | Rechecks availability immediately before creation; if occupied, marks the selection expired. |
| Cancellation | Cancels a pending request without creating an event. |
| AI safeguards | Prompt directs model not to invent pricing, request passwords, or claim a booking without system confirmation. |

### Setup and deployment prerequisites

1. Import an authorized, sanitized copy of the draft into n8n and review the node configuration.
2. Configure credentials for OpenAI, Google Calendar and Instagram using n8n credential storage; set the Meta webhook verification secret securely.
3. Create the booking Data Table with the required columns and select a dedicated discovery-call calendar.
4. Confirm eligible permissions, Meta App Review and business configuration. Verify that the API version and endpoint are appropriate before publishing.
5. Use a test account and distinct callback paths while testing; do not enable a duplicate webhook simultaneously with an existing production workflow.
6. Remove test-pinned data and run the test matrix in `docs/testing.md`.

### Known limitations / risks

- The recovered export is an inactive draft, not a production-ready deployment certificate.
- Concurrent requests could still race between availability recheck and calendar creation; add atomic reservation or idempotency protection.
- Review duplicate and batched webhook events, request signature validation, retry behavior, token expiry and messaging-window restrictions.
- Minimize and protect personal information stored in booking state; define retention and deletion.
- Do not assume that Messenger, WhatsApp or restaurant-specific variants are present in this export.

## 2. MEVRA AI — Internship Discovery and Analysis Agent

**Status:** Local Python prototype; source-backed features described, but live behavior has not been re-tested for this portfolio.  
**Sources:** `MEVRA-Agent-v0.1.zip`, `MEVRA-source.zip`, `MEVRA-update-v1.sh` (archived versions, reviewed without executing installers).

### Problem

Searching multiple job boards and comparing internship requirements with a candidate's skills is repetitive and time-consuming.

### Solution

A local Streamlit application discovers public internship postings, scores them using rules, filters eligibility and geography, optionally evaluates fit with a local language model, and tracks applications that the user has already submitted.

### Technology stack

Python, Streamlit, SQLite, HTTP/JSON APIs, Greenhouse and Lever public job-board endpoints, Ollama (`qwen2.5:3b`), regex-based filters.

### Architecture

```mermaid
flowchart TD
  A[Greenhouse and Lever public listings] --> B[Python fetch and normalize]
  B --> C[Category and eligibility rules]
  C --> D[SQLite jobs and descriptions]
  D --> E[Streamlit dashboard]
  D --> F[Local Ollama analysis]
  G[Private resume input] --> F
  F --> H[Advisory score, matches, gaps]
  H --> I[Local analysis cache]
  I --> E
  E --> J[Open employer application]
  J --> K[User submits manually]
  K --> L[Record confirmed submission]
  L --> D
```

### Source-backed capabilities

- Discovers listings from configured Greenhouse and Lever public boards and normalizes job metadata.
- Uses limited concurrent requests, URL-based deduplication, and retry handling in the later archived update.
- Targets AI, software engineering, automation, machine learning, data science and IT categories.
- Filters job titles and location signals against undergraduate/US-oriented criteria; uncertain matches remain for manual review.
- Provides keyword-based scoring and an optional local LLM advisory analysis against a private resume.
- Validates core model output fields and caches results by a hash of the input; later archived code adds batch analysis and CSV export.
- Provides official application links and a manual submission tracker with a cap of 50 recorded submissions per day.

### Safety and limitations

The recovered code **does not submit applications automatically**. It supports discovery, preparation and tracking. The cap applies to recorded manual submissions; it does not enforce limits on external actions. The scoring is advisory and is not a hiring probability. Board names, eligibility, current availability and AI-generated statements require human verification. Resume content stays local in the reviewed Ollama analysis configuration; never commit a resume, applicant data, config secrets or generated cover letters to a public repository.

## 3. MEVRA AI — Voice AI Receptionist

**Status:** Functional calling prototype (developer-reported milestone). Further integration and production validation are ongoing; voice source and call traces are not available for independent review.

### Engineering milestone

The developer successfully got the AI voice agent to work with phone calls, extending MEVRA AI beyond text-based chat. This is a functional prototype milestone, not a claim of production readiness, a particular telephony provider, or validated autonomous booking.

### Business objective

Provide a conversational phone interface for service businesses so callers can ask questions and request appointments or reservations without requiring every inquiry to be handled manually.

### Scope and evidence

| Capability | Status |
| --- | --- |
| Phone-call functionality | Successfully made to work, as reported by the developer |
| Inbound call reception and conversational inquiries | Intended scope; direction and detailed behavior need source/log verification |
| Appointment or reservation integration | Development objective; end-to-end confirmation not yet verified |
| Call quality, response latency and interruption handling | Not measured in available evidence |
| Telephony provider, speech models and deployment configuration | Not yet documented from source |

See [Voice AI technical case study](docs/voice-ai-receptionist.md) for the engineering design, evidence checklist, safe rollout considerations and interview-ready explanation. The conceptual call architecture is explicitly distinguished from the actual implementation.

## 4. Other reported agents and integrations

The author reports three business AI agents, four workflow automations and five API integrations. Only the Instagram export could be inspected among the business workflows. The local internship tool is documented as a separate project, not automatically counted as one of those three agents. Messenger, WhatsApp and other reservation variants should be documented from their actual exports or source code when supplied.

## Evaluation

See [Testing and evidence plan](docs/testing.md) for reproducible tests and definitions of useful metrics across messaging, voice calling and internship discovery. No pass rates or latency measurements have been fabricated.

## Portfolio sharing

This package contains documentation only. The original artifacts may include applicant data, account identifiers or private business information. Publish only sanitized source, mock examples, and redacted screenshots or diagrams. Never publish API keys, tokens, private resumes, customer information, actual calendar data, credential IDs or live webhook URLs.

## Source notes

- Instagram design: recovered textual contents of the archived n8n workflow export, including its explicit draft and setup notes.
- Internship application: source inspection of recovered ZIP files and archived update code, without running installers, accessing accounts or making application submissions.
- Author-reported scope and status: project discussions and resume information, including the later confirmation that phone-call functionality worked.

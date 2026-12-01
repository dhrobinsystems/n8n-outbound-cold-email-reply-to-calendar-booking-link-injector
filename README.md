# n8n-outbound-cold-email-reply-to-calendar-booking-link-injector

**Production-grade n8n automation that detects positive `"interested, send times"` cold email replies, resolves the assigned Account Executive (AE), queries Google Calendar FreeBusy API across working hours, and drafts a personalized threaded reply containing the AE's timezone-adjusted scheduling link and 3 exact availability slots.**

```
+-----------------------+     +----------------------------+     +-----------------------+
|  Gmail Unread Poll    | --> | Normalize & Strip Reply   | --> |  Idempotency Guard    |
|  (Bounce/OOO Filter)  |     | Thread History             |     |  (Static Key Cache)   |
+-----------------------+     +----------------------------+     +-----------------------+
                                                                            |
                       +----------------------------------------------------+
                       v
        +------------------------------+       +----------------------------------+
        | OpenAI JSON Intent & TZ      |       | HubSpot Contact & Owner Lookup   |
        | Classifier (+ Regex Backup)  |       | (Parallel Branch)                |
        +------------------------------+       +----------------------------------+
                       |                                        |
                       +-------------------+--------------------+
                                           v
                        +-------------------------------------+
                        | Resolve AE, Booking URL & Prospect  |
                        | IANA Timezone + Confidence Gate     |
                        +-------------------------------------+
                                           |
                                           v
                        +-------------------------------------+
                        | Google Calendar FreeBusy Query      |
                        | (AE Calendar + Buffer Padding)      |
                        +-------------------------------------+
                                           |
                                           v
                        +-------------------------------------+
                        | 3-Slot Engine (Distinct Weekdays,   |
                        | Dual-TZ Formatting, URL Params)     |
                        +-------------------------------------+
                                           |
                       +-------------------+--------------------+
                       | DRY_RUN_MODE=true                      | DRY_RUN_MODE=false
                       v                                        v
        +------------------------------+       +----------------------------------+
        | Emit Dry-Run Audit Payload   |       | Create Threaded Gmail Draft      |
        | (Zero External Mutations)    |       | (Human-in-the-Loop Review)       |
        +------------------------------+       +----------------------------------+
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Speed-to-lead on positive cold email replies directly determines meeting conversion rates, yet naive auto-responders create severe brand and operational risks (replying to unsubscribes, offering double-booked times, or leaking wrong timezones). This architecture solves each failure mode explicitly:

| Problem / Operational Risk | Engineering Solution in This Workflow |
| :--- | :--- |
| **Auto-sending hallucinated or inappropriate replies** | **Human-in-the-loop Gmail Drafts:** The workflow creates a threaded Gmail Draft (`gmail.compose`) rather than firing `messages.send`, allowing the SDR or AE to verify context in one click before sending. |
| **Duplicate drafts on polling retries or restarts** | **Two-layer idempotency:** Combines Gmail search exclusion (`-label:BOOKING_DRAFT_CREATED`) with a bounded 5,000-entry `threadId:messageId` static cache in n8n workflow global state. |
| **Quoted thread history polluting intent classification** | **Deterministic thread-stripper:** Strips `>` quote blocks, `On <date> ... wrote:` headers, and `--- Original Message ---` footers before passing text to the classifier so original pitch copy is never misread as prospect intent. |
| **LLM downtime, latency, or invalid JSON output** | **Resilient fallback classifier:** Configures 3 retries with backoff on the OpenAI HTTP node (`onError: continueRegularOutput`) and falls back to calibrated positive/negative regex matchers if JSON parsing fails. |
| **Timezone confusion between Prospect and AE** | **Dual-timezone rendering + URL prefill:** Validates IANA timezones via `Intl.DateTimeFormat`, formats every proposed slot in the prospect's timezone (with the AE's timezone appended when different), and appends `?timezone=<IANA>&email=<prospect>` to the AE's booking link. |
| **Back-to-back meeting fatigue or double bookings** | **Padded FreeBusy windowing:** Queries Google Calendar `/freeBusy` directly for the assigned AE and pads every busy interval by `BUFFER_MINUTES` (default `15m`) on both sides before scanning 30-minute candidate boundaries within `AE_WORK_START_HOUR`–`AE_WORK_END_HOUR`. |
| **Accidental live mutations during setup** | **Safe-by-default `DRY_RUN_MODE`:** Defaults to `true` whenever `DRY_RUN_MODE` is unset or anything other than exact `'false'`, producing a complete audit object without touching Gmail Drafts. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### Mermaid Execution Diagram

```mermaid
flowchart TD
    T1["Gmail Trigger - Unread Replies"] --> N1["Normalize Config & Strip Reply Thread"]
    N1 --> N2["Check Idempotency Guard"]
    N2 --> G1{"If New & Valid Prospect Email"}
    G1 -- "False / Duplicate" --> S1["Log Skipped Reply"]
    G1 -- "True" --> P1["Classify Reply Intent & Timezone (LLM)"]
    G1 -- "True" --> P2["HubSpot - Lookup Contact & AE Owner"]
    P1 --> M1["Merge Intent & CRM Data"]
    P2 --> M1
    M1 --> N3["Resolve AE & Prospect Timezone"]
    N3 --> G2{"If Positive Meeting Reply"}
    G2 -- "False / Low Confidence" --> S1
    G2 -- "True" --> C1["Google Calendar - Query AE FreeBusy"]
    C1 --> N4["Compute 3 TZ-Adjusted Slots & Compose Draft"]
    N4 --> G3{"If Live Mode (DRY_RUN_MODE == false)"}
    G3 -- "True (Live)" --> D1["Gmail - Create Threaded Reply Draft"]
    G3 -- "False (Dry Run)" --> A1["Record Idempotency & Audit Log"]
    D1 --> A1
```

### Stage-by-Stage Node Reference

1. **Stage 1 — Trigger (`Gmail Trigger - Unread Replies`)**
   - Polls Gmail every 2 minutes with `simple: false` so full RFC 5322 headers (`Message-ID`, `In-Reply-To`, `References`, `From`, `Subject`) are available.
   - Pre-filters out `mailer-daemon`, `postmaster`, `"Automatic reply"`, `"Out of Office"`, `"Undeliverable"`, and threads already tagged `-label:BOOKING_DRAFT_CREATED`.
2. **Stage 2 — Config Normalization & Thread Sanitization (`Normalize Config & Strip Reply Thread` & `Check Idempotency Guard`)**
   - Reads `$env` variables with bounded numeric clamping (`SLOT_DURATION_MINUTES` clamped `15..120`, `BUFFER_MINUTES` clamped `0..60`, `LOOKAHEAD_DAYS` clamped `1..21`).
   - Extracts clean prospect email and first name from the `From` header.
   - Truncates quoted reply chains so downstream classification analyzes only the prospect's new message.
   - Checks `$getWorkflowStaticData('global').processedKeys` against `threadId:messageId`.
3. **Stage 3 — Parallel Intent Classification & CRM Owner Lookup (`Classify Reply Intent & Timezone (LLM)` & `HubSpot - Lookup Contact & AE Owner`)**
   - **Left branch:** Calls OpenAI `/v1/chat/completions` (`gpt-4o-mini`, `temperature: 0`, `response_format: json_object`) to classify into one of 7 canonical intents and extract any explicit timezone or day/time preference mentioned in the email.
   - **Right branch:** Queries HubSpot CRM `/crm/v3/objects/contacts/search` by exact `email` to retrieve `hubspot_owner_id`, `company`, `hs_timezone`, and `ip_timezone`.
4. **Stage 4 — Merging, AE Routing & Confidence Gate (`Merge Intent & CRM Data`, `Resolve AE & Prospect Timezone`, `If Positive Meeting Reply`)**
   - Combines both parallel outputs by item position.
   - Executes deterministic regex fallback if the LLM node errored or returned malformed JSON.
   - Resolves the AE record from `AE_ROUTING_MAP_JSON` keyed by `hubspot_owner_id` (falling back to `DEFAULT_AE_*` when unmapped or missing).
   - Selects the highest-priority valid IANA timezone across: `(1) LLM detected_timezone -> (2) HubSpot hs_timezone -> (3) HubSpot ip_timezone -> (4) DEFAULT_PROSPECT_TIMEZONE`.
   - Routes only `intent === 'POSITIVE_MEETING_REQUEST'` with `confidence >= INTENT_CONFIDENCE_THRESHOLD` forward; all other replies terminate cleanly at `Log Skipped Reply`.
5. **Stage 5 — Availability Engine (`Google Calendar - Query AE FreeBusy` & `Compute 3 TZ-Adjusted Slots & Compose Draft`)**
   - Posts a `timeMin` (`now + MIN_LEAD_HOURS`) to `timeMax` (`now + LOOKAHEAD_DAYS`) FreeBusy query for `assignedAe.email`.
   - Applies `BUFFER_MINUTES` padding around every busy interval.
   - Performs a two-pass scan on a 30-minute grid within `AE_WORK_START_HOUR`–`AE_WORK_END_HOUR` (Monday–Friday in the AE's timezone):
     - **Pass 1:** Selects at most 1 open slot per distinct calendar day so the prospect gets multi-day variety.
     - **Pass 2:** Backfills additional open slots on available weekdays if fewer than `SLOTS_TO_PROPOSE` days had availability.
   - Builds the parameterized booking URL and renders the plain-text reply body.
6. **Stage 6 — Safety Gate, Draft Creation & Audit (`If Live Mode`, `Gmail - Create Threaded Reply Draft`, `Record Idempotency & Audit Log`)**
   - When `DRY_RUN_MODE` is `true`, skips Gmail mutation and records the full preview payload in `Record Idempotency & Audit Log`.
   - When `DRY_RUN_MODE` is `false`, creates a threaded Gmail Draft (`threadId` preserved, AE CC'd when distinct from prospect) and persists the idempotency key.

---

## Prerequisites & Required Scopes / Credentials

### Software & Runtime

- **n8n Version:** `v1.65.0` or newer (self-hosted Docker/Node or n8n Cloud).
- **Environment Variable Access:** Ensure `N8N_BLOCK_ENV_ACCESS_IN_NODE` is set to `false` on self-hosted instances so Code nodes can read `$env` configuration safely.

### API Credentials & Minimum OAuth Scopes

| Service | n8n Credential Type | Placeholder Name in `workflow.json` | Required Scopes / Permissions |
| :--- | :--- | :--- | :--- |
| **Gmail** | `gmailOAuth2` | `YOUR_GMAIL_CREDENTIAL` | `https://www.googleapis.com/auth/gmail.readonly`, `https://www.googleapis.com/auth/gmail.compose`, `https://www.googleapis.com/auth/gmail.labels` |
| **Google Calendar** | `googleCalendarOAuth2Api` | `YOUR_GOOGLE_CALENDAR_CREDENTIAL` | `https://www.googleapis.com/auth/calendar.freebusy` (or `calendar.readonly`) with domain/shared FreeBusy visibility on AE calendars |
| **HubSpot CRM** | `hubspotAppToken` | `YOUR_HUBSPOT_CREDENTIAL` | Private App token with `crm.objects.contacts.read` (and `crm.objects.owners.read` if syncing owner IDs) |
| **OpenAI** | `openAiApi` | `YOUR_OPENAI_CREDENTIAL` | Standard API key with access to `gpt-4o-mini` chat completions |

### Pre-Run Checklist

- [ ] Create the Gmail label `BOOKING_DRAFT_CREATED` (or match your custom `PROCESSED_GMAIL_LABEL` value) in the monitored SDR/outbound inbox.
- [ ] Verify that the connected Google Calendar account has **See only free/busy (hide details)** or higher sharing access to every AE email configured in `AE_ROUTING_MAP_JSON`.
- [ ] Confirm `DRY_RUN_MODE=true` is set in your `.env` before activating the workflow for the first time.

---

## Quick Start & Staged Go-Live Steps

### Stage 1: Import & Configure Environment

1. Copy `.env.example` to `.env` and populate your non-secret routing defaults and `AE_ROUTING_MAP_JSON`:
   ```bash
   cp .env.example .env
   ```
2. Open your n8n workspace, navigate to **Workflows -> Import from File**, and select `workflow.json`.
3. Open each credentialed node (`Gmail Trigger - Unread Replies`, `Classify Reply Intent & Timezone (LLM)`, `HubSpot - Lookup Contact & AE Owner`, `Google Calendar - Query AE FreeBusy`, `Gmail - Create Threaded Reply Draft`) and bind your n8n credentials.

### Stage 2: Dry-Run Validation (Zero External Writes)

1. Confirm `DRY_RUN_MODE=true` in your n8n environment.
2. Send a synthetic test email from a test address (`zzz_test_prospect@example.invalid` or a controlled internal test mailbox) to the monitored inbox with subject `Re: Quick question on outbound workflow` and body:
   ```text
   Hi there — yes, interested! Can you send over some times next week? I'm in CST.
   ```
3. Click **Execute Workflow** manually in n8n and inspect the output of `Record Idempotency & Audit Log`:
   - Verify `status` equals `"DRY_RUN_PREVIEW"`.
   - Verify `prospectTimezone` resolved to `"America/Chicago"`.
   - Verify `slotsProposed` contains 3 valid future weekday slots with zero overlap against the AE's calendar.
   - Verify `draftPayload.body` renders both `America/Chicago` and the AE's timezone cleanly.

### Stage 3: Live Draft Mode Go-Live

1. Switch `DRY_RUN_MODE=false` in your n8n environment and restart/reload n8n if required for env changes.
2. Toggle the workflow **Active** in the top-right corner of the n8n editor.
3. Monitor the first 5 live executions in **Executions** and review the generated drafts inside Gmail's **Drafts** folder before sending.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `DRY_RUN_MODE` | `boolean` | `true` | Safety switch. Only exact string `'false'` enables live Gmail Draft creation. Any other value runs in preview/audit mode. |
| `DEFAULT_AE_NAME` | `string` | `Alex Rivera` | Fallback AE display name used when a prospect has no `hubspot_owner_id` or the owner ID is absent from `AE_ROUTING_MAP_JSON`. |
| `DEFAULT_AE_EMAIL` | `string` | `ae-queue@example.invalid` | Fallback AE calendar email queried in Google Calendar FreeBusy and CC'd on the reply draft. |
| `DEFAULT_AE_TIMEZONE` | `string` | `America/New_York` | IANA timezone used to enforce working hours on the fallback AE's calendar. |
| `DEFAULT_AE_BOOKING_URL` | `string` | `https://calendar.example.invalid/book/alex-rivera` | Base scheduling link (Calendly, Chili Piper, HubSpot Meetings, Cal.com, etc.) appended with `?timezone=...&email=...`. |
| `AE_ROUTING_MAP_JSON` | `json` | `{}` | JSON object mapping HubSpot `hubspot_owner_id` strings to `{ "name", "email", "timezone", "bookingUrl" }`. |
| `DEFAULT_PROSPECT_TIMEZONE` | `string` | `America/New_York` | Fallback IANA timezone if neither the reply text nor HubSpot CRM provides a valid timezone. |
| `SLOT_DURATION_MINUTES` | `integer` | `30` | Meeting duration in minutes (`15`–`120`). |
| `BUFFER_MINUTES` | `integer` | `15` | Padding subtracted before and added after every existing busy event (`0`–`60`). |
| `LOOKAHEAD_DAYS` | `integer` | `7` | Search horizon in calendar days from current timestamp (`1`–`21`). |
| `MIN_LEAD_HOURS` | `integer` | `4` | Minimum notice window in hours before the earliest proposed slot (`1`–`72`). |
| `SLOTS_TO_PROPOSE` | `integer` | `3` | Target number of open slots injected into the reply body (`1`–`5`). |
| `AE_WORK_START_HOUR` | `integer` | `9` | Start of AE's daily booking window in AE's local 24-hour clock (`0`–`23`). |
| `AE_WORK_END_HOUR` | `integer` | `17` | End of AE's daily booking window in AE's local 24-hour clock (`1`–`24`). |
| `INTENT_CONFIDENCE_THRESHOLD` | `float` | `0.80` | Minimum classifier confidence (`0.50`–`0.99`) required to classify a reply as a qualified meeting request. |
| `PROCESSED_GMAIL_LABEL` | `string` | `BOOKING_DRAFT_CREATED` | Gmail label excluded by the trigger query to prevent re-processing labeled threads. |
| `SLACK_ALERT_CHANNEL` | `string` | `YOUR_SLACK_CHANNEL_NAME` | Target channel identifier for optional failure/escalation notifications. |

---

## Data / Payload / Field / Assertion Reference

### 1. `AE_ROUTING_MAP_JSON` Schema

```json
{
  "1001": {
    "name": "Alex Rivera",
    "email": "alex.rivera@example.invalid",
    "timezone": "America/New_York",
    "bookingUrl": "https://calendar.example.invalid/book/alex-rivera"
  },
  "1002": {
    "name": "Priya Nair",
    "email": "priya.nair@example.invalid",
    "timezone": "Europe/London",
    "bookingUrl": "https://calendar.example.invalid/book/priya-nair"
  }
}
```

### 2. LLM Classification Output Contract

| Field | Allowed Values / Type | Downstream Usage |
| :--- | :--- | :--- |
| `intent` | `POSITIVE_MEETING_REQUEST`, `POSITIVE_INFO_ONLY`, `REFERRAL`, `OBJECTION`, `UNSUBSCRIBE`, `OUT_OF_OFFICE`, `OTHER` | Only `POSITIVE_MEETING_REQUEST` advances to calendar availability lookup. |
| `confidence` | `number` (`0.0`–`1.0`) | Must be `>= INTENT_CONFIDENCE_THRESHOLD` (`0.80` default). |
| `detected_timezone` | IANA string (e.g., `America/Los_Angeles`) or `null` | Highest-priority timezone source when valid per `Intl.DateTimeFormat`. |
| `preferred_days_or_times` | `string` or `null` | Captured in audit logs for SDR context when reviewing the draft. |
| `summary` | `string` (<= 20 words) | Stored in execution audit output for quick triage. |

### 3. Timezone Resolution Precedence

1. `classification.detectedTimezone` (explicitly stated in the prospect's email reply, e.g., `"I'm on PST"` -> `America/Los_Angeles`)
2. `crm.properties.hs_timezone` (HubSpot contact timezone property)
3. `crm.properties.ip_timezone` (HubSpot inferred IP timezone property)
4. `config.defaultProspectTimezone` (configured safe default)

---

## Error Handling, Rate Limits & Edge Cases

- **OpenAI API Failures (`429 Rate Limit`, `5xx`, or Timeout):** Configured with `retry: { maxTries: 3, waitBetweenTries: 1500 }` and `onError: continueRegularOutput`. If all retries fail or the response is non-JSON, `Resolve AE & Prospect Timezone` automatically executes a deterministic positive/negative phrase classifier so hot leads are never dropped silently.
- **HubSpot Contact Not Found or API Error:** If a prospect replies from an alias not yet in HubSpot or HubSpot returns a transient error (`onError: continueRegularOutput`), the workflow gracefully routes the reply to `DEFAULT_AE_*` rather than halting execution.
- **Google Calendar FreeBusy Permissions or Full Calendar:** If `calData.errors` is returned (e.g., `notFound` or `groupTooBig`) or an AE's calendar is completely booked across `LOOKAHEAD_DAYS`, `selectedSlots` returns `[]` and the draft automatically substitutes a clean fallback bullet pointing directly to the AE's booking link instead of failing or proposing unverified times.
- **Weekend & Cross-Midnight Boundary Safety:** Candidate slot checks evaluate both `localStart` and `localEnd` in the AE's IANA timezone, verifying `isWeekday` (`Mon`–`Fri`), `startMinutes >= workStartHour * 60`, `endMinutes <= workEndHour * 60`, and `endMinutes > startMinutes` (preventing midnight rollover).
- **Concurrency & Duplicate Executions:** Because `Check Idempotency Guard` checks `threadId:messageId` against workflow static data (capped at the most recent 5,000 keys), overlapping poll intervals will not create duplicate drafts.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Workflow runs but `status` is always `DRY_RUN_PREVIEW` | `DRY_RUN_MODE` is unset or set to `TRUE` / `1` | Set `DRY_RUN_MODE=false` (exact lowercase string) in your n8n environment variables and reload the instance. |
| `slotsProposed` is empty (`[]`) even though AE has open hours | Connected Google Calendar user lacks FreeBusy read permission on `assignedAe.email` | Share the AE's Google Calendar with the service/OAuth user with at least **See only free/busy** permission, and inspect `availability.freeBusyErrors` in the node output. |
| All replies route to `DEFAULT_AE_EMAIL` | `hubspot_owner_id` is missing on the contact or not mapped in `AE_ROUTING_MAP_JSON` | Verify `AE_ROUTING_MAP_JSON` is valid single-line JSON and keys match HubSpot Owner IDs as strings (`"1001"`). |
| Code node throws `access to env vars denied` | Self-hosted n8n has environment variable access blocked in Code nodes | Set `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` in your n8n container/server environment and restart n8n. |
| Automated Out-of-Office replies trigger drafts | Custom OOO subject line bypassed the Gmail search query | Add the custom OOO phrase to the `-subject:(...)` exclusion list in `Gmail Trigger - Unread Replies` and add a matching regex to `negativePatterns` in `Resolve AE & Prospect Timezone`. |
| Draft appears in Gmail without threading under the original email | `gmailThreadId` was empty or stripped | Ensure `Gmail Trigger - Unread Replies` has `simple: false` enabled so `threadId` is passed into `Gmail - Create Threaded Reply Draft`. |

---

## Repository Layout

```text
n8n-outbound-cold-email-reply-to-calendar-booking-link-injector/
├── workflow.json              # Complete importable n8n workflow definition (v1.65+)
├── README.md                  # Full architectural, setup, configuration & troubleshooting guide
├── DISCLAIMER.md              # Standalone liability limitation & outbound automation risk notice
├── LICENSE                    # MIT License (2026 dhRobin Systems)
├── CHANGELOG.md               # Version history following Keep a Changelog
├── .env.example               # Sanitized environment variable template with safe defaults
├── .gitignore                 # Standard ignores for secrets, env files, logs, and OS artifacts
└── examples/
    └── sample-output.md       # Sanitized execution output, slot calculation trace, and rendered email draft
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-outbound-cold-email-reply-to-calendar-booking-link-injector`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.

# Changelog

All notable changes to `n8n-outbound-cold-email-reply-to-calendar-booking-link-injector` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-01

### Added
- **Gmail Reply Polling & Thread Sanitization:** Added `Gmail Trigger - Unread Replies` with bounce/OOO exclusions and `Normalize Config & Strip Reply Thread` to isolate new prospect reply text from quoted email threads.
- **Two-Layer Idempotency Protection:** Added static global `threadId:messageId` deduplication alongside Gmail label filtering (`BOOKING_DRAFT_CREATED`) to prevent duplicate drafts across polling cycles.
- **Hybrid Intent & Timezone Classification:** Added OpenAI `gpt-4o-mini` strict JSON classifier paired with a deterministic regex fallback classifier for resilient offline/error handling.
- **HubSpot Owner Routing & Timezone Precedence:** Added parallel HubSpot contact lookup (`hubspot_owner_id`, `hs_timezone`, `ip_timezone`) and `AE_ROUTING_MAP_JSON` mapping with safe queue fallback.
- **Google Calendar FreeBusy 3-Slot Engine:** Added padded FreeBusy availability scanning (`BUFFER_MINUTES`, `MIN_LEAD_HOURS`, `LOOKAHEAD_DAYS`, `AE_WORK_START_HOUR`–`AE_WORK_END_HOUR`) with multi-day variety prioritization and dual-timezone formatting.
- **Safe-by-Default Dry-Run & Draft Injection:** Added `DRY_RUN_MODE=true` default safety gate and human-in-the-loop `Gmail - Create Threaded Reply Draft` node.
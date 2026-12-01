# Disclaimer & Liability Limitation

**Repository:** `n8n-outbound-cold-email-reply-to-calendar-booking-link-injector`  
**Copyright:** © 2026 dhRobin Systems

## 1. Educational & Architectural Demonstration Purpose

All n8n workflow definitions (`workflow.json`), JavaScript code snippets, configuration templates, and documentation in this repository are provided strictly for educational, reference, and architectural demonstration purposes. Nothing in this repository constitutes legal, compliance, deliverability, or commercial advice.

## 2. No Warranties & Limitation of Liability

THIS SOFTWARE AND ALL ASSOCIATED ARTIFACTS ARE PROVIDED **"AS IS"**, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, UPTIME, OR NON-INFRINGEMENT.

In no event shall the author or **dhRobin Systems** be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, but not limited to, lost revenue, missed sales opportunities, double-booked meetings, damaged domain reputation, corrupted CRM records, API overage charges, or business interruption) arising in any way out of the use, misuse, modification, or inability to use this workflow, even if advised of the possibility of such damage.

## 3. Outbound Email, Calendar & CRM Automation Risks

Connecting automated workflows to live email inboxes, calendar providers, LLM APIs, and CRM systems introduces inherent operational risks:

- **Misclassification & False Positives:** Large language models and heuristic filters can misinterpret sarcasm, objections, legal notices, or unsubscribe requests as positive meeting interest. Always keep human-in-the-loop Gmail Draft review enabled rather than configuring unsupervised auto-send.
- **Calendar & Timezone Discrepancies:** Daylight Saving Time (DST) transitions, unshared secondary calendars, tentative holds, or misconfigured working-hour offsets can result in suboptimal or conflicting time proposals.
- **CRM & Routing Drift:** Stale `hubspot_owner_id` mappings in `AE_ROUTING_MAP_JSON` can route prospects to the wrong Account Executive or expose internal scheduling URLs to unintended recipients.
- **API Rate Limits & Quotas:** Aggressive polling intervals or high inbox reply volumes may exhaust Gmail, Google Calendar, HubSpot, or OpenAI API rate limits.

## 4. User Compliance & Testing Responsibility

By deploying or adapting this repository, you acknowledge and agree that you are solely responsible for:

1. **Regulatory & Anti-Spam Compliance:** Ensuring all outbound email follow-ups, tracking parameters, and prospect data processing comply with applicable laws and regulations, including **CAN-SPAM**, **GDPR**, **UK GDPR**, **CCPA/CPRA**, **CASL**, and local electronic communications statutes.
2. **Provider Terms of Service:** Complying with all acceptable use policies, OAuth verification requirements, and rate limits of Google Workspace (Gmail & Google Calendar), HubSpot, OpenAI, Slack, and n8n.
3. **Staged Verification:** Testing thoroughly in an isolated staging environment with `DRY_RUN_MODE=true` and synthetic test accounts (`example.invalid`) prior to connecting production mailboxes, live AE calendars, or live CRM workspaces.
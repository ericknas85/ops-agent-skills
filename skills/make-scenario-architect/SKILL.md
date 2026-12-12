---
name: make-scenario-architect
description: Designs production-grade Make.com (and Zapier) automation scenarios with strict JSON validation, error handlers, idempotency, rate-limit protection, and operations budget estimation. Use when designing, auditing, or troubleshooting Make.com scenarios, AI pipelines, or webhook-to-API integrations.
---

# Make Scenario Architect (`make-scenario-architect`)

Design reliable, low-cost, production-ready Make.com automation scenarios that do not break silently when scaled.

## Core Principles

1. **Never trust raw LLM output:** Always enforce structured JSON outputs (schema/response_format) and add a `Parse JSON` + validation filter before writing to any production API (Shopify, CRM, ERP, WhatsApp).
2. **Design for operations efficiency:** Minimize unnecessary iterators, polling loops, and redundant `Set Variable` modules. Estimate exact operations per run.
3. **Fail loudly and safely:** Every external HTTP/API or AI module must have an explicit error handling strategy (`Break`, `Resume`, or `Ignore` + alert to Slack/WhatsApp/Email + status log).

## Workflow

### Step 1: Scenario Blueprint
Define the scenario contract before listing modules:
- **Trigger:** Instant Webhook (preferred) vs. Scheduled Polling (specify interval).
- **Idempotency Key:** Unique ID (e.g., `order_id`, `sku`, `message_id`) checked against a Data Store or spreadsheet to prevent duplicate processing.
- **Inputs & Outputs:** Exact fields expected in and written out.

### Step 2: Module-by-Module Architecture
List every module in execution order using a structured table:

| # | Module | Action / Endpoint | Key Config / Mapping | Ops Cost |
|---|---|---|---|---|
| 1 | Webhooks | Custom Webhook | Receive payload | 1 |
| 2 | Data Store | Search / Check ID | Prevent duplicate run | 1 |
| 3 | HTTP / AI | Gemini / Claude API | Structured JSON output | 1 |
| 4 | JSON | Parse JSON | Validate required keys | 1 |
| 5 | Router | Valid vs. Fallback | Filter: required fields exist | 0 |

### Step 3: Error Handling & Observability
Specify for each critical module:
- **Retryable errors (429 Rate Limit, 5xx Timeout):** Attach `Break` directive (e.g., 3 retries, 5-minute interval).
- **Data/Schema errors (400 Bad Request, missing JSON field):** Route to fallback branch, log error payload to an Error Log table (Google Sheets / AppSheet / Data Store), and notify the human owner.
- **Run Logging:** Always write `run_id`, `timestamp`, `status` (`SUCCESS` / `FAILED`), and `duration` back to the operational tracker.

### Step 4: Operations & Cost Estimate
Calculate:
- **Ops per single execution**
- **Projected monthly ops** (`ops_per_run * monthly_volume`)
- **Recommended Make.com tier** and optimization tips (e.g., batching, webhooks instead of polling, combining `Set Multiple Variables`).

## Anti-Patterns to Avoid
- Passing unparsed free-text LLM output directly into GraphQL/REST mutations.
- Using 1-minute polling schedules when an instant webhook is available.
- Leaving scenarios without a fallback alert when an API token expires or a schema changes.

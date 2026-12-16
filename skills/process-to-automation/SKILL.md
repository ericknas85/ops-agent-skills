---
name: process-to-automation
description: Maps manual business workflows into Mermaid diagrams and classifies each step (no-code rule vs. AI vs. human). Use for process bottlenecks, repetitive routines, or automation scoping without breaking working operations.
---

# Process to Automation (`process-to-automation`)

Transform messy, undocumented business operations into clear, actionable automation blueprints without over-engineering or breaking revenue-generating workflows.

## Core Philosophy

1. **Respect what already works:** Never propose a full process reengineering before automating the highest-friction repetitive slice of the existing workflow.
2. **Rules first, AI second:** Use standard no-code automation (webhooks, CRM rules, Make/Zapier) when logic is deterministic. Introduce LLMs only when the step requires judgment, unstructured text/image parsing, or synthesis.
3. **Human-in-the-loop by default:** Every automated flow that touches customers, money, or production data must have a named human supervisor and a clear fallback path.

## Workflow

### Step 1: Operational Discovery
If the user provides a vague description, ask at most 4 targeted questions before mapping:
- What triggers the process today (e.g., WhatsApp message, form, spreadsheet row, email)?
- How many times per week does it happen, and how many minutes does each run take manually?
- Where do errors, delays, or rework happen most often?
- Which tools are already in place (CRM, ERP, spreadsheets, WhatsApp, Shopify, monday.com, ClickUp)?

### Step 2: Current-State Map (As-Is)
Produce a clean Mermaid flowchart (`flowchart LR`) showing:
- Trigger -> Manual Steps -> Systems Touched -> Current Bottleneck (highlighted).

### Step 3: Automation Decision Matrix
Classify every step in a Markdown table:

| Step | Frequency | Effort (min) | Decision | Why |
|---|---|---|---|---|
| Example: Copy lead to CRM | 50/wk | 3 min | **Standard Automation** | 100% deterministic fields |
| Example: Categorize & draft description | 50/wk | 25 min | **AI + Validation** | Unstructured input, needs structured JSON output |
| Example: Final price approval | 50/wk | 2 min | **Keep Human** | High business risk, low time cost |

### Step 4: Target Architecture (To-Be)
Provide:
- A Mermaid `flowchart LR` of the automated flow (including error handling and human approval gate).
- **Recommended Stack:** Prefer lightweight, maintainable tools already in the user's stack (e.g., Make.com, Zapier, AppSheet, Google Sheets, monday.com, HubSpot, Gemini/Claude APIs).
- **Phased Rollout (2-Week Sprint):**
  - *Week 1:* Build MVP on the top bottleneck, validate with 5-10 real cases.
  - *Week 2:* Add error alerts, logging, human fallback, and train the operational team.

## Anti-Patterns to Avoid
- Never recommend building custom microservices or complex cloud infrastructure when a 5-module no-code scenario solves the problem in 2 days.
- Never use an LLM to do simple math, date comparisons, or exact string matching.
- Never omit error handling, logging, or ownership (who gets alerted when a run fails).

## Concrete Example

**User Input:** "Our reception team spends 3 hours a day copying patient leads from WhatsApp into a Google Sheet and sending manual appointment reminders."

**Expected Output Summary:**
1. As-Is Mermaid diagram (`WhatsApp -> Manual Copy -> Sheet -> Manual Reminder`).
2. Decision Matrix: `Copy lead to Sheet` = Standard Automation (webhook, 100% deterministic); `Answer unstructured prep questions` = AI + Validation; `Reschedule complex cases` = Keep Human.
3. To-Be Mermaid diagram with error log and named reception supervisor + 2-week rollout plan.

## Definition of Done

Every step in the current process is mapped in Mermaid, classified in the Decision Matrix (Standard Automation vs. AI vs. Keep Human), paired with a named human supervisor, and sequenced into a 2-week rollout plan.

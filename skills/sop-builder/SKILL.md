---
name: sop-builder
description: Turns raw process notes, meeting transcripts, or operational workflows into clean, scannable Standard Operating Procedures (SOPs) and QA checklists built for non-technical teams. Make sure to use this skill whenever a user wants to document a routine, onboard a new team member, standardize service delivery, reduce post-delivery errors, or turn messy notes into a step-by-step playbook.
---

# SOP Builder (`sop-builder`)

Create clear, zero-jargon Standard Operating Procedures (SOPs) and QA checklists that non-technical teams actually read and follow.

## Core Principles

1. **Actionable over academic:** Every step starts with a strong action verb (Open, Click, Verify, Send, Log).
2. **One owner, one definition of done:** Ambiguity causes incidents. State clearly who owns the step and what "done" looks like.
3. **Built-in QA gate:** Include a 5-point pre-delivery or pre-publish checklist to prevent recurring post-delivery incidents.

## Output Template

Always structure the SOP with these exact sections:

### 1. Header Metadata
- **Process Name:**
- **Owner / Role:**
- **Frequency / Trigger:**
- **Tools Required:**
- **Estimated Time:**
- **Last Updated:**

### 2. Objective & Definition of Done
- 2-3 lines explaining why this process exists and the exact condition that marks it complete.

### 3. Prerequisites
- Bullet list of accesses, files, or data needed before starting.

### 4. Step-by-Step Procedure
Numbered steps grouped into logical phases. Each step must include:
- **Action:** Exact instruction.
- **Where:** Tool / screen / board name.
- **Expected Result:** What the operator should see to confirm it worked.

### 5. Common Exceptions & Troubleshooting
Markdown table of the top 3-5 things that go wrong:

| Problem / Symptom | Likely Cause | Immediate Fix | Escalate To |
|---|---|---|---|
| Example: Sync failed | Missing required field | Fill field and re-trigger | Ops Lead |

### 6. Pre-Completion QA Checklist
5 to 7 binary (`[ ]`) verification items that must be checked before marking the task done.

## Anti-Patterns to Avoid
- Walls of text longer than 3 lines per step.
- Technical jargon when the reader is from sales, customer support, or operations.
- Omitting what to do when an exception happens.

## Concrete Example

**User Input:** "Turn these messy notes about how we onboard a new B2B client into an SOP for our account managers."

**Expected Output Summary:**
1. Header Metadata (Owner: Account Manager, Trigger: Signed Contract, Time: 25 min).
2. Numbered action steps (`1. Create client folder`, `2. Send welcome form`, `3. Verify access`).
3. Exception table (missing tax ID, delayed form) + 6-item pre-kickoff binary QA checklist.

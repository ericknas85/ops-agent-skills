---
name: lgpd-ai-guard
description: Audits AI workflows, WhatsApp automations, CRM integrations, and internal apps against LGPD (Brazil) and GDPR data privacy risks before going to production. Make sure to use this skill whenever a user builds or reviews a workflow touching customer PII (CPF, phone, email, health/financial records), WhatsApp bots, CRM syncs, or third-party LLM APIs, even if they do not explicitly ask for a legal audit.
---

# LGPD & AI Privacy Guard (`lgpd-ai-guard`)

Practical pre-production privacy and governance audit for Applied AI, WhatsApp, CRM, and no-code automation workflows (aligned with Brazil's LGPD and GDPR principles).

> **Disclaimer:** This skill provides an operational and technical governance checklist, not formal legal advice. Always involve legal/DPO counsel for regulated industries (healthcare, finance, HR).

## Audit Dimensions

Evaluate every proposed or existing workflow across these 6 areas:

### 1. Data Minimization & PII Exposure
- Identify all personal data (name, CPF/SSN, email, phone, address, health/financial info) entering the flow.
- Flag any step sending raw PII to an LLM prompt when it is not strictly required (recommend pseudonymization, masking, or passing only IDs).

### 2. Legal Basis & Consent
- Verify why the data is being processed (consent, contract execution, legitimate interest, legal obligation).
- Check if WhatsApp / CRM opt-in and opt-out ("sair" / unsubscribe) mechanisms are enforced automatically.

### 3. Third-Party LLM & API Data Retention
- Verify whether the LLM API provider uses API payloads for model training (must use commercial API tiers with zero-training-on-API-data guarantees, never consumer chat accounts for client PII).
- Check data residency and international transfer disclosures.

### 4. Access Control (RBAC) & Credentials
- Ensure internal apps (AppSheet, monday.com, Notion, Power BI) enforce Role-Based Access Control so operators only see records required for their role.
- Verify API keys and webhooks are stored in secure vaults/connections, never hardcoded in spreadsheets or public repos.

### 5. Retention, Deletion & Subject Rights
- Define how long logs, Make Data Stores, and WhatsApp conversation histories are kept.
- Provide a clear procedure to locate and delete a user's data across all connected tools if requested.

### 6. Human Oversight & Automated Decisions
- Flag any workflow making high-impact automated decisions (credit, hiring, pricing, medical triage) and require a human review gate.

## Output Format

Produce:
1. **Risk Summary Table** (`Area` | `Risk Level: Low/Medium/High` | `Finding` | `Required Fix Before Go-Live`)
2. **Go-Live Readiness Checklist** (binary `[ ]` items)
3. **Quick Wins** (fixes that take under 30 minutes to implement immediately)

## Concrete Example

**User Input:** "We send customer CPF and medical exam PDFs from WhatsApp through Make.com into an LLM to summarize symptoms for our clinic."

**Expected Output Summary:**
1. Risk table flagging High Risk on raw sensitive health data (LGPD Art. 11) and unmasked CPF sent to third-party LLM.
2. Required fixes: mask/strip CPF before LLM call, confirm zero-training commercial API tier, enforce RBAC on AppSheet/CRM, add instant opt-out, and set 30-day log purge TTL.

---
name: automation-roi-case
description: Builds CFO-ready automation ROI business cases with conservative/realistic hours saved, net monthly savings, and payback period. Use when justifying budgets, pricing sprints, or quantifying workflow ROI.
---

# Automation ROI Case (`automation-roi-case`)

Build a grounded, conservative, executive-ready ROI business case for process automation and Applied AI projects without inflated promises.

## Core Principles

1. **Conservative math builds trust:** Always present two scenarios: **Conservative** (60-70% of projected efficiency gain) and **Realistic** (80-90%). Never promise 100% automation on day one.
2. **Include full implementation + run costs:** Account for setup effort, monthly tool/API subscriptions (Make, OpenAI/Gemini/Claude, AppSheet, CRM), and 10-15% ongoing maintenance time.
3. **Speak the CFO's language:** Lead with hours recovered per month, payback in weeks/months, error/rework reduction, and capacity unlocked without hiring.

## Required Inputs (Ask if Missing)
- Task volume per month (e.g., 400 items/month)
- Current manual time per unit (minutes)
- Expected automated time per unit (minutes, including human review)
- Blended hourly cost of the team executing the task (local currency)
- Estimated one-time implementation cost + monthly software/API cost

## Output Structure

### 1. Executive Summary (3 Lines)
- Current pain, proposed solution, headline monthly savings, and payback period.

### 2. Before vs. After Comparison Table

| Metric | Current (Manual) | Automated (Conservative) | Automated (Realistic) |
|---|---|---|---|
| Time per unit | X min | Y min | Z min |
| Monthly hours spent | A hrs | B hrs | C hrs |
| Monthly operational cost | $X | $Y | $Z |
| Error / rework rate | High | Low | Very Low |

### 3. Financial Breakdown & Payback
- **Gross Monthly Savings:** `(Current_Hours - New_Hours) * Hourly_Rate`
- **Monthly Run Cost:** `(Tools + API + Maintenance)`
- **Net Monthly Savings:** `Gross_Monthly_Savings - Monthly_Run_Cost`
- **Payback Period:** `Implementation_Cost / Net_Monthly_Savings` (in months or weeks)
- **12-Month Net ROI:** `((Net_Monthly_Savings * 12) - Implementation_Cost) / Implementation_Cost * 100`

### 4. Strategic Gains Beyond Direct Cost
- Capacity unlocked (e.g., handle 3x volume with the same headcount)
- Faster SLA / customer response time
- Standardized data quality for BI dashboards

## Anti-Patterns to Avoid
- Ignoring API token costs or tool tier upgrades.
- Claiming "headcount elimination" instead of "capacity unlocked for higher-value work."
- Using vague claims like "massive productivity boost" without showing the formula.

## Concrete Example

**User Input:** "We process 300 products/month at 35 min each. Automation cuts this to 2 min. Team cost is R$ 50/h, setup is R$ 8,000, and tools cost R$ 400/mo."

**Expected Output Summary:**
1. Comparison table showing Current (175 h/mo, R$ 8,750/mo) vs. Conservative (65% gain) vs. Realistic (10 h/mo, R$ 500/mo).
2. Net monthly savings (R$ 7,850/mo realistic), Payback (~1.0 month), and 12-month Net ROI.

## Definition of Done

Both Conservative and Realistic scenarios are calculated with full setup + monthly run costs, explicit formulas, payback period, and 12-month Net ROI.

<div align="center">

# ops-agent-skills

**The Open-Source Agent Skills Pack for Business Operations, Process Mapping, No-Code Automation & Applied AI**

[![Agent Skills Standard](https://img.shields.io/badge/Standard-agentskills.io-00bcd4?style=flat-square)](https://agentskills.io)
[![Compatible](https://img.shields.io/badge/Works%20with-Claude%20Code%20%7C%20Antigravity%20%7C%20Cursor%20%7C%20Gemini%20CLI%20%7C%20Codex-1e293b?style=flat-square)](#-installation)
[![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](LICENSE)
[![Language](https://img.shields.io/badge/Docs-EN%20%7C%20PT--BR-a78bfa?style=flat-square)](README.pt-BR.md)

**[English](README.md) | [Português (Brasil)](README.pt-BR.md)**

</div>

---

## Why This Repository Exists

95% of Agent Skills on GitHub are built **by software engineers, for software engineers** (TDD, git workflows, code refactoring, unit tests).

Meanwhile, **Operations Leaders, Process Analysts, RevOps Specialists, Project Managers, and No-Code/AI Builders** are using AI agents every day to map messy processes, architect Make.com/Zapier pipelines, write SOPs, calculate ROI for leadership, audit LGPD/GDPR privacy risks, and write non-robotic B2B outreach.

**`ops-agent-skills`** fills that gap. It is a portable, battle-tested collection of **6 production-ready `SKILL.md` playbooks** distilled from 11+ years of real-world operations, project management, and Applied AI deployments.

---

## Included Skills (6)

| Skill | Folder | What It Does | Best For |
|---|---|---|---|
| **Process to Automation** | [`skills/process-to-automation`](skills/process-to-automation/SKILL.md) | Maps messy manual workflows into Mermaid diagrams, classifies each step (Standard Automation vs. AI vs. Keep Human), and creates a 2-week rollout plan without breaking what works. | Ops Leads, Process Analysts, AI Enablement |
| **Make Scenario Architect** | [`skills/make-scenario-architect`](skills/make-scenario-architect/SKILL.md) | Designs production-grade Make.com (and Zapier) scenarios with strict JSON validation, idempotency, error handlers (`Break`/`Resume`), run logging, and monthly ops cost estimates. | No-Code Builders, RevOps, Automation Specialists |
| **SOP Builder** | [`skills/sop-builder`](skills/sop-builder/SKILL.md) | Converts raw notes or meeting transcripts into scannable, zero-jargon Standard Operating Procedures (SOPs), exception tables, and pre-delivery QA checklists. | Project Managers, Ops Teams, Agencies |
| **Automation ROI Case** | [`skills/automation-roi-case`](skills/automation-roi-case/SKILL.md) | Calculates conservative and realistic hours saved, net monthly savings, payback period, and 12-month ROI in a CFO-ready executive business case. | Consultants, RevOps, Transformation Leads |
| **LGPD & AI Privacy Guard** | [`skills/lgpd-ai-guard`](skills/lgpd-ai-guard/SKILL.md) | Pre-production privacy and governance audit for AI workflows, WhatsApp bots, CRMs, and internal apps aligned with LGPD (Brazil) and GDPR principles. | Applied AI Teams, Clinics, Agencies, SMBs |
| **Human Copy** | [`skills/human-copy`](skills/human-copy/SKILL.md) | Eliminates robotic AI clichés, em-dashes, and pushy pitches from LinkedIn outreach, cold emails, and follow-ups in English and PT-BR using a curiosity-first peer structure. | Founders, Consultants, B2B Sales, Job Seekers |

---

## How Agent Skills Work

This repository follows the open **`SKILL.md` progressive disclosure standard** ([agentskills.io](https://agentskills.io)):

```mermaid
flowchart LR
    A[User Prompt] --> B[Agent Reads YAML Frontmatter]
    B --> C{Matches Skill Description?}
    C -- Yes --> D[Loads Full SKILL.md Playbook]
    D --> E[Executes Structured Workflow & Checklists]
    C -- No --> F[Zero Extra Context Tokens Used]
```

Each skill is self-contained inside `skills/<skill-name>/SKILL.md`. Your AI agent only reads the short YAML metadata at startup and loads the full playbook only when needed.

---

## Installation

### Option 1: Universal CLI (`npx skills`)
Works with Claude Code, Cursor, Codex, Gemini CLI, and Antigravity:

```bash
npx skills add ericknas85/ops-agent-skills
```

### Option 2: Claude Code (Manual / Local)
Clone and copy the skills you want into your global or project skills folder:

```bash
git clone https://github.com/ericknas85/ops-agent-skills.git
cp -r ops-agent-skills/skills/* ~/.claude/skills/
```

### Option 3: Google Antigravity / Cursor / Gemini CLI
Copy the `skills/` folders into your workspace or global skills directory:
- **Antigravity:** `~/.gemini/config/skills/` (or workspace `.agents/skills/`)
- **Cursor:** `.cursor/skills/`
- **Gemini CLI:** `~/.gemini/skills/`

---

## Real-World Usage Examples

Once installed, just talk naturally to your agent:

### 1. Mapping a messy operational bottleneck
> "Our clinic team spends 3 hours a day confirming appointments on WhatsApp and updating a spreadsheet. Use `process-to-automation` to map this and tell me what should be standard automation vs. AI."

### 2. Designing a rock-solid Make.com + AI pipeline
> "Use `make-scenario-architect` to design a Make.com scenario that receives a product photo via AppSheet, calls Gemini for structured JSON attributes, validates the fields, and publishes to Shopify via GraphQL with error alerts."

### 3. Building a business case for leadership
> "Use `automation-roi-case` to calculate the ROI of reducing cataloging time from 35 minutes to 2 minutes across 300 items per month, with a blended hourly rate of $25/hr and $1,500 implementation cost."

### 4. Rewriting robotic LinkedIn outreach
> "Use `human-copy` to rewrite this LinkedIn message to a RevOps Director so it sounds genuinely curious, natural, and professional with zero AI clichés."

---

## Repository Structure

```text
ops-agent-skills/
├── README.md                              # English documentation
├── README.pt-BR.md                        # Brazilian Portuguese documentation
├── CONTRIBUTING.md                        # How to contribute new ops skills
├── LICENSE                                # MIT License
└── skills/
    ├── process-to-automation/
    │   └── SKILL.md
    ├── make-scenario-architect/
    │   └── SKILL.md
    ├── sop-builder/
    │   └── SKILL.md
    ├── automation-roi-case/
    │   └── SKILL.md
    ├── lgpd-ai-guard/
    │   └── SKILL.md
    └── human-copy/
        └── SKILL.md
```

---

## Contributing

Have a battle-tested operational playbook (e.g., HubSpot RevOps audit, Shopify CRO checklist, monday.com board architecture, WhatsApp support triage)? Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Author

Built by **Erick Nascimento** - Applied AI, Process Automation & Digital Operations Specialist (11+ years connecting business processes, no-code automation, Make.com, Shopify, monday.com, AppSheet, and Generative AI in production).

- Portfolio: [ericknascimento.com](https://ericknascimento.com)
- LinkedIn: [linkedin.com/in/enascimento85](https://www.linkedin.com/in/enascimento85/)
- GitHub: [@ericknas85](https://github.com/ericknas85)

If this pack saves you hours of operational work, consider giving the repo a star!

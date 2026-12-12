# Contributing to ops-agent-skills

Thank you for your interest in contributing to `ops-agent-skills`!

## Guidelines for New Skills

1. **Stay focused on real operations:** Skills should solve concrete business, operations, process, RevOps, no-code automation, or governance challenges (not generic coding tasks).
2. **Follow the `SKILL.md` standard:**
   - Place each skill in `skills/<kebab-case-name>/SKILL.md`.
   - Include valid YAML frontmatter with `name` (matching the folder name) and a clear `description` explaining both *what* the skill does and *when* the agent should trigger it.
3. **Be practical and structured:** Include clear steps, output templates (tables or checklists), and an "Anti-Patterns to Avoid" section.
4. **No fluff or em-dashes:** Keep instructions concise, direct, and easy for both humans and AI agents to parse.

## Submitting a Pull Request

1. Fork this repository.
2. Create a feature branch (`git checkout -b feat/add-my-skill`).
3. Add your skill under `skills/<your-skill-name>/SKILL.md` and update the catalog table in `README.md` and `README.pt-BR.md`.
4. Open a Pull Request describing the operational problem your skill solves.

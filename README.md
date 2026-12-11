# Hackathon Playbook

A reusable Agent Skill for 3–5 week hackathons, short finals and multi-round competitions. Built from real retrospectives: **SkillForge** (Sokrates Agentic AI Hackathon 2026, 2nd place), **Mindster** (GDGoC ITB STACK 2026, semifinal), and **Kiroween 2026** (Devpost).

## Install

Clone this repository and copy the entire skill folder into your project:

```bash
git clone https://github.com/fadilaisy/hackathon-playbook.git
mkdir -p .github/skills
cp -R hackathon-playbook/.github/skills/hackathon-playbook .github/skills/
```

- **GitHub Copilot:** use `.github/skills/` for a project or `~/.copilot/skills/` for personal use.
- **Claude Code:** copy the skill folder to `.claude/skills/` or `~/.claude/skills/`.
- **Codex and compatible agents:** copy the skill folder into `.agents/skills/` where supported.
- **Claude app:** zip the skill folder itself, including its references, and upload it as a custom skill.
- **Without an agent:** read the playbook directly at kickoff and each checkpoint.

See [GitHub agent skills documentation](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills).

## Workflow

| Stage | Deliverable |
| --- | --- |
| Kickoff | Official rules, rubric, sponsor research, decision log |
| Idea selection | Evidence-based problem shortlist, scored ideas, PRD, TDD, proposal and HTML prototype |
| Build | Working core loop, tests and deployment evidence |
| Validate | Mentor feedback, real user tests, baseline comparison |
| Pitch | Demo, impact evidence and judge Q&A |
| Freeze | Submission checklist, rehearsal and disclosure |
| After | Retrospective and playbook improvements |

**Hard gate:** do not generate ideas before researching the sponsors, track and recurring problems.

## Example prompts

- "Kick off a new hackathon using the hackathon-playbook skill."
- "Research the sponsors and score ideas against the official rubric."
- "Review our MVP and PRs against the judging criteria."
- "Audit submission readiness and identify release blockers."

## Contents

- [SKILL.md](.github/skills/hackathon-playbook/SKILL.md) — agent workflow and acceptance gates.
- [Full playbook](.github/skills/hackathon-playbook/references/playbook.md) — original guidance and retrospectives.
- [Templates](.github/skills/hackathon-playbook/references/templates.md) — research, scoring, decisions, validation, freeze and retro.

Historical lessons are not current event rules. Verify each competition's official requirements.

## Author

Fadil Aisy — Informatics Engineering, UIN Jakarta.

No license has been specified.

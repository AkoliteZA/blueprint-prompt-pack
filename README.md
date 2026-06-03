# Blueprint Prompt Pack

Blueprint Prompt Pack is a Hermes skill/workflow for turning app ideas into UI-approved, mockup-backed, goal-mode-ready build packages.

Core rule:

> Do not start building a UI-bearing app until the UI direction is clear, selected, written down, and attached or referenced for the build agent.

## Contents

- `skills/idea-workflow/blueprint-prompt-pack/SKILL.md` — Hermes skill definition
- `skills/idea-workflow/blueprint-prompt-pack/templates/` — starter templates

## Install into Architect profile

```bash
mkdir -p ~/.hermes/profiles/architect/skills/idea-workflow
cp -R skills/idea-workflow/blueprint-prompt-pack ~/.hermes/profiles/architect/skills/idea-workflow/
```

Restart/new Hermes session to load the skill in the active skill list.

## Workflow

```text
idea capture → product brief → UI spec → mockups → UI gate → implementation spec → GOAL_PACK.md → build readiness review
```

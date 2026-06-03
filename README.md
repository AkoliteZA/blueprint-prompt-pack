# Blueprint Prompt Pack

Blueprint Prompt Pack is a Hermes skill/workflow for turning app ideas into **UI-approved, mockup-backed, goal-mode-ready build packages**.

Core rule:

> Do not start building a UI-bearing app until the UI direction is clear, selected, written down, and attached or referenced for the build agent.

The point is to avoid the common AI-build failure mode where the agent builds a technically functional app with a generic or wrong interface, then the next pass becomes a major redesign. Blueprint Prompt Pack front-loads the product and UI decisions so the build agent implements an already-approved design.

## What it actually does

Blueprint Prompt Pack creates a staged app-build package that answers three questions before code starts:

1. **What product are we building?**
   - target user
   - problem/purpose
   - core workflow
   - required inputs/outputs
   - MVP scope
   - non-goals

2. **What should the app look and feel like?**
   - required screens
   - layout and navigation
   - fields, controls, and actions
   - states such as empty/loading/error/success/first-run
   - visual direction
   - mockup prompts
   - selected mockups or text-only visual direction
   - final written UI requirements

3. **How should a goal-mode coding agent build and verify it?**
   - implementation spec
   - full `GOAL_PACK.md`
   - compact Codex `/goal` runner when needed
   - blocker and stop rules
   - screenshot/fidelity evidence requirements
   - final build readiness verdict

The workflow is:

```text
idea capture
→ product brief
→ UI spec
→ mockup prompts
→ selected mockups / final UI requirements
→ UI build gate
→ implementation spec
→ GOAL_PACK.md
→ build readiness review
```

## Why this exists

The existing packs are useful separately:

- the **Idea Workflow** is good at shaping an idea into product/design/implementation artifacts;
- the **Goal Prompt Pack** is good at packaging a final autonomous build prompt with mockups, acceptance criteria, blocker rules, and `/goal` output.

Blueprint Prompt Pack combines the best parts of both, but adds one stricter rule:

> UI design is not optional polish. For UI-bearing apps, the UI must pass a build gate before implementation starts.

That means after the app is built, the expected follow-up work should be:

- bug fixes;
- small visual fidelity corrections;
- missing states;
- feature additions;

not:

- redesigning the whole interface;
- changing all screens after code already exists;
- asking the build agent to reinterpret the app's UX from scratch.

## Relationship to the two source packs

Blueprint Prompt Pack was made from the workflow boundaries of these two existing packs:

- **Idea Workflow / `idea-superpowers-suite`** — source pack for broad idea capture, product/design thinking, UI-brief staging, and implementation handoff discipline.
  - Public repo: https://github.com/AkoliteZA/hermes-agent-supwerpowers-chatgpt
- **Goal Prompt Pack / `goal-prompt-pack`** — source pack for spec → UI mockups → final autonomous goal prompt packaging.
  - Public repo: https://github.com/AkoliteZA/goal-prompt-pack

Blueprint Prompt Pack is not a replacement for either source pack. It is the stricter bridge between them for UI-bearing apps where the UI must be decided before implementation starts.

### 1. Idea Workflow / `idea-superpowers-suite`

Blueprint Prompt Pack borrows the **front-end product thinking** from the idea workflow.

The idea workflow remains the best choice when the user wants broad idea development:

```text
rough idea → clarification → product/design doc → optional UI brief → implementation handoff → spec review
```

Blueprint Prompt Pack uses that same style of thinking for the early stages:

- capture the rough idea;
- clarify the target user and product purpose;
- define MVP scope and non-goals;
- identify the app's main screens and flows;
- record data/platform/integration constraints;
- avoid jumping into stack/build decisions too early.

But Blueprint Prompt Pack is stricter than the normal idea workflow for app UI work. It does not treat the UI stage as optional when visual quality matters. It requires a UI gate before implementation planning and final goal execution.

Use the normal idea workflow when:

- the idea is still exploratory;
- the output is mainly a design doc or product note;
- UI quality is not the key risk;
- the user wants a broader Superpowers-style package without a mandatory mockup gate.

Use Blueprint Prompt Pack when:

- the deliverable is an app/product build package;
- the UI should be decided before build;
- mockups or selected visual direction should drive implementation;
- the user wants to avoid rebuilding the UI after the first coding pass.

### 2. Goal Prompt Pack / `goal-prompt-pack`

Blueprint Prompt Pack borrows the **goal-mode execution packaging** from Goal Prompt Pack.

Goal Prompt Pack remains the best choice when the user only wants:

```text
product/UI summary → mockup prompts/references → GOAL_PACK.md → compact /goal
```

It can work standalone or as a plug-in to existing idea artifacts.

Blueprint Prompt Pack uses that same final packaging style, including:

- high-fidelity mockup prompts;
- generated/selected mockup references;
- mockup-to-written-requirement translation;
- visual fidelity acceptance criteria;
- full `GOAL_PACK.md`;
- compact Codex `/goal` runner under 4,000 characters when Codex is the target;
- blocker rules;
- stop/loop rules;
- screenshot evidence requirements;
- final report format.

The difference is ordering and enforcement.

Goal Prompt Pack can create the UI spec and mockup prompts as part of final prompt preparation. Blueprint Prompt Pack makes that UI process a required earlier phase, then blocks implementation until the UI build gate passes.

Use Goal Prompt Pack when:

- the user already has enough product/UI context and just needs the final build prompt;
- the task is mostly prompt packaging;
- the UI-first build gate is not necessary;
- the app is non-UI or the user explicitly accepts text-only direction.

Use Blueprint Prompt Pack when:

- the user wants Goal Prompt Pack-style mockups, but before implementation;
- the selected UI should become the build target;
- the final goal should tell the agent not to redesign or genericize the interface;
- screenshots and visual fidelity review are required before completion.

## Artifact outputs

For a full app workflow, Blueprint Prompt Pack produces:

```text
ideas/<app-slug>/
  README.md
  00-idea-capture.md
  01-product-design-brief.md
  02-ui-spec.md
  03-ui-mockup-pack/
    mockup-prompts.md
    selected-mockups/
    ui-review.md
    final-ui-requirements.md
  04-ui-build-gate.md
  05-implementation-spec.md
  06-goal-pack/
    GOAL_PACK.md
  07-build-readiness-review.md
```

### Source-of-truth rules

| Concern | Source of truth |
|---|---|
| Product behavior, user, problem, scope, non-goals | `01-product-design-brief.md` |
| UI/screens/inputs/layout/states | `03-ui-mockup-pack/final-ui-requirements.md` |
| Build architecture, stack, milestones, verification commands | `05-implementation-spec.md` |
| Goal-mode execution prompt | `06-goal-pack/GOAL_PACK.md` |
| Final readiness verdict | `07-build-readiness-review.md` |

Mockups are visual references. The written final UI requirements are the implementation contract. If mockups and written requirements conflict, written requirements control product behavior/data/privacy, while mockups guide layout/style.

## UI build gate

The required UI gate is:

```text
04-ui-build-gate.md
```

Allowed verdicts:

- `PASS` — UI is ready for build.
- `PASS WITH ASSUMPTIONS` — safe assumptions are documented; build can proceed.
- `BLOCKED — NEED MOCKUPS` — required mockups are missing.
- `BLOCKED — NEED UI DECISION` — user/design decision is required.
- `SKIPPED BY USER` — user explicitly skipped the UI gate.

Hard rule:

```text
Do not create the final build goal or start implementation unless the UI build gate is PASS, PASS WITH ASSUMPTIONS, or SKIPPED BY USER.
```

## What the final goal tells the build agent

The generated `GOAL_PACK.md` and compact `/goal` runner should tell the coding agent to:

- treat the selected UI as pre-approved;
- not redesign the app;
- not simplify the UI into a generic SaaS/dashboard layout;
- implement the written product requirements;
- match the selected mockups/final UI requirements for layout, hierarchy, controls, states, spacing, density, and visual direction;
- capture screenshots for required screens;
- compare implementation screenshots against the selected mockups and written UI requirements;
- perform one focused UI fidelity pass before finalizing;
- stop and report real blockers instead of guessing.

## Contents of this repository

- `skills/idea-workflow/blueprint-prompt-pack/SKILL.md` — Hermes skill definition.
- `skills/idea-workflow/blueprint-prompt-pack/templates/blueprint-package-readme-template.md` — package README/status map template.
- `skills/idea-workflow/blueprint-prompt-pack/templates/ui-build-gate-template.md` — UI gate template.
- `skills/idea-workflow/blueprint-prompt-pack/templates/goal-pack-template.md` — starter `GOAL_PACK.md` template with compact `/goal` section.

## Install into Architect profile

```bash
mkdir -p ~/.hermes/profiles/architect/skills/idea-workflow
cp -R skills/idea-workflow/blueprint-prompt-pack ~/.hermes/profiles/architect/skills/idea-workflow/
```

Restart or start a new Hermes session to load the skill in the active skill list.

## Quick routing guide

```text
Need broad idea/product exploration only?
→ use idea-superpowers-suite

Need only a final autonomous build prompt or Codex /goal?
→ use goal-prompt-pack

Need an app workflow where UI mockups/final UI requirements must be approved before build?
→ use blueprint-prompt-pack
```

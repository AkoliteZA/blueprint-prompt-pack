---
name: blueprint-prompt-pack
description: "Use when turning an app/product idea into a UI-approved, mockup-backed, goal-mode-ready build package where the UI must be finalized before implementation starts."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [idea-workflow, ui-design, mockups, goal-prompt, codex, app-builds]
    related_skills: [idea-superpowers-suite, idea-to-design-doc, idea-to-ui-design-brief, idea-to-implementation-doc, goal-prompt-pack]
---
# Blueprint Prompt Pack

## Overview

Blueprint Prompt Pack turns a rough app or product idea into a **UI-approved, mockup-backed, goal-mode-ready build package**.

Its core rule is simple:

> Do not start building a UI-bearing app until the UI direction is clear, selected, written down, and attached or referenced for the build agent.

This workflow combines product/idea prompting with Goal Prompt Pack-style mockups and goal-oriented execution. It is for creating apps that should look intentional from the first build pass, so post-build work is mostly bug fixes, small fidelity corrections, and feature additions — not a full redesign.

## When to Use

Use this skill when the user asks to:

- turn an app/product idea into a build-ready prompt pack;
- create a Codex `/goal` or Hermes goal prompt where UI quality matters;
- design the UI before building the app;
- generate or prepare mockups as the build target;
- avoid generic UI output from coding agents;
- create a one-stop idea → UI → mockup → implementation → goal workflow;
- build a polished app where the screens, inputs, layout, and visual direction must be decided before implementation.

Do not use when:

- the user only wants a quick idea note;
- the product has no user interface and a normal implementation plan is enough;
- the user asks for an open-ended exploration without a bounded build target;
- the user asks to immediately debug an existing app;
- the user explicitly wants to skip UI design for a backend/CLI/API task.

## Design Principle

A coding agent should not invent the app's design while building. The app should enter implementation with:

- target users and core flows defined;
- required screens and states listed;
- visible inputs and actions decided;
- mockups generated, selected, or explicitly skipped;
- selected UI translated into written requirements;
- visual acceptance criteria included in the build goal.

## Default Artifact Layout

Use local Markdown files first. For a new app idea:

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

For a lighter single-file package, keep the same sections inside one `BLUEPRINT_PROMPT_PACK.md`, but preserve the same stage order.

## Protocol

### 1. Capture the product idea

Create `00-idea-capture.md` with:

- working title;
- one-line summary;
- problem / opportunity;
- target user;
- initial feature list;
- known constraints;
- desired output: Codex, Hermes, generic coding agent, or undecided.

Ask concise questions only for decisions that materially affect the UI, MVP, architecture, or goal prompt.

### 2. Create the product design brief

Create `01-product-design-brief.md` before UI work.

Include:

- product purpose;
- user and problem;
- core user journey;
- must-have capabilities;
- important inputs and outputs;
- data/persistence needs;
- platform target;
- scope and non-goals;
- product feel;
- open questions and assumptions.

The design brief owns the product truth. Later artifacts may summarize it, but should not silently redefine it.

### 3. Create the UI spec

Create `02-ui-spec.md` for UI-bearing apps.

Include:

- design goals;
- navigation model;
- screen list;
- screen-by-screen layout requirements;
- required fields, inputs, controls, and actions;
- component inventory;
- density, spacing, color, typography, and motion direction;
- empty, loading, error, success, first-run, and permissions states;
- responsive behavior;
- accessibility requirements;
- visual non-goals.

The UI spec must be specific enough to prevent generic SaaS/dashboard filler.

### 4. Run the mockup loop

Create `03-ui-mockup-pack/mockup-prompts.md`.

Generate or prepare prompts for the minimum set of screens needed to define the app visually. Default set:

1. primary/home screen;
2. main workflow/action screen;
3. detail/library/settings screen, whichever is central;
4. result/output/secondary screen, if relevant.

For each mockup prompt, include:

- platform and device/frame;
- target user;
- screen purpose;
- exact content/components to show;
- layout and hierarchy;
- fields/inputs/actions;
- visual direction;
- density/spacing;
- what to avoid;
- instruction that the output should be a realistic product UI screenshot, not marketing art.

If image generation is available, generate mockups. If Codex is the target and Codex image generation is preferred, write Step 1 copy/paste prompts for the user to generate the mockups there.

### 5. Review and select the UI direction

Create `03-ui-mockup-pack/ui-review.md`.

For each generated or candidate mockup, record:

- what works;
- what fails;
- which parts to keep;
- conflicts with the product/UI spec;
- accessibility or responsiveness concerns;
- implementation risks.

Select one direction or merge specific elements from multiple mockups. Do not let the build agent choose the app's design unless the user explicitly delegates that decision.

### 6. Translate mockups into written UI requirements

Create `03-ui-mockup-pack/final-ui-requirements.md`.

Extract the chosen visual direction into text:

- final screen list;
- layout rules;
- component rules;
- spacing/density rules;
- color and typography direction;
- required content examples;
- responsive behavior;
- state requirements;
- visual acceptance criteria;
- mockup paths or attachment instructions.

Mockups are visual references. The written UI requirements are the implementation contract. If mockups and written requirements conflict, written requirements control behavior/data/privacy, while mockups guide visual layout/style.

### 7. Enforce the UI build gate

Create `04-ui-build-gate.md` before implementation planning.

Allowed verdicts:

- `PASS` — UI is ready for build.
- `PASS WITH ASSUMPTIONS` — safe assumptions are documented; build can proceed.
- `BLOCKED — NEED MOCKUPS` — required mockups are missing.
- `BLOCKED — NEED UI DECISION` — user/design decision is required.
- `SKIPPED BY USER` — user explicitly skipped the UI gate.

Hard gate:

> Do not create the final build goal or start implementation unless the UI build gate is `PASS`, `PASS WITH ASSUMPTIONS`, or `SKIPPED BY USER`.

A UI-bearing app should not proceed with vague instructions like "make it polished" or "use a modern dashboard UI."

### 8. Create the implementation spec

Create `05-implementation-spec.md` only after the UI gate is complete.

Include:

- recommended stack and rationale;
- data model/storage;
- frontend structure tied to the selected UI;
- backend/API/integration needs;
- security and secrets handling;
- implementation milestones;
- testing and verification commands;
- screenshot capture requirements;
- known risks;
- acceptance criteria.

Implementation planning consumes the selected UI. It should not reopen product/UI decisions unless a real blocker is discovered.

### 9. Create the goal pack

Create `06-goal-pack/GOAL_PACK.md`.

For Codex Desktop, also produce a compact `/goal` runner under 4,000 characters that references `GOAL_PACK.md` and selected mockups.

The goal pack should include:

- product spec summary;
- UI spec summary;
- selected mockup references or attachment placeholders;
- final written UI requirements;
- implementation requirements;
- visual fidelity requirements;
- acceptance criteria;
- blocker rules;
- stop/loop rules;
- required final report format.

For Hermes/generic agents, the goal may include more inline context, but still reference the canonical artifacts when possible.

### 10. Build readiness review

Create `07-build-readiness-review.md` after the goal pack.

Review:

- product clarity;
- UI gate verdict;
- whether selected mockups and written UI requirements are present;
- whether implementation tasks are bounded;
- whether the final goal prompt includes verification and screenshots;
- whether unresolved questions are blockers or safe assumptions.

Verdicts:

- `READY FOR GOAL BUILD`
- `READY AFTER MOCKUPS`
- `READY WITH ASSUMPTIONS`
- `NEEDS PRODUCT CLARIFICATION`
- `NEEDS UI DECISION`
- `NOT READY`

## UI Build Gate Checklist

Before build, verify:

- [ ] Product purpose and MVP flow are clear.
- [ ] Required screens are listed.
- [ ] Required inputs, controls, and actions are listed.
- [ ] Empty/loading/error/success/first-run states are addressed or explicitly deferred.
- [ ] Mockup prompts exist for critical screens.
- [ ] Mockups are generated/selected, or the user explicitly chose text-only mode.
- [ ] Selected direction is translated into written UI requirements.
- [ ] Visual acceptance criteria are checkable.
- [ ] Final build prompt tells the agent not to redesign the app.
- [ ] Final build prompt requires screenshots and at least one UI fidelity pass.

## Final Goal Prompt Requirements

The final build goal must instruct the coding agent to:

- treat the selected UI requirements as pre-approved;
- not redesign, simplify, or replace the selected UI with generic patterns;
- implement all required screens and states;
- capture screenshots for required screens;
- compare screenshots against selected mockups and written UI requirements;
- perform one focused UI fidelity correction pass before finalizing;
- report commands run, screenshot paths, acceptance checklist, known deviations, and blockers.

## Handoffs

- Use `idea-to-design-doc` when only the product/design brief is needed.
- Use `idea-to-ui-design-brief` when only UI design direction is needed.
- Use `goal-prompt-pack` when only the final autonomous goal prompt is needed.
- Use this skill when the user wants the combined UI-first product-to-goal workflow.

## Common Pitfalls

1. **Building before the UI is decided.** This causes generic output and later redesign work. Enforce the UI gate.
2. **Letting mockups be the only spec.** Convert mockups into written requirements.
3. **Asking the build agent to design during implementation.** The build agent should implement the selected design, not choose it.
4. **Skipping inputs and states.** The UI must include the fields, buttons, states, and content the user actually wants.
5. **Oversized Codex goals.** Save full context in `GOAL_PACK.md`; keep `/goal` under 4,000 characters.
6. **Pixel-perfect loops.** Require meaningful fidelity, but stop on minor pixel deltas that do not affect product quality.
7. **Conflicting artifacts.** Product brief controls behavior; final UI requirements control UI; goal pack packages both.

## Verification Checklist

- [ ] Product design brief exists or is included.
- [ ] UI spec exists for UI-bearing apps.
- [ ] Mockup prompts exist for critical screens.
- [ ] Mockups are selected or text-only mode is explicit.
- [ ] Final UI requirements translate the mockups into text.
- [ ] UI build gate is `PASS`, `PASS WITH ASSUMPTIONS`, or explicitly `SKIPPED BY USER` before build.
- [ ] Implementation spec was created after the UI gate.
- [ ] `GOAL_PACK.md` references the selected UI and mockups.
- [ ] Codex `/goal`, if present, is under 4,000 characters.
- [ ] Build readiness review reports an honest verdict.

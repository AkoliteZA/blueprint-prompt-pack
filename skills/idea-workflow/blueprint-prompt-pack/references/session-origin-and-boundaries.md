# Blueprint Prompt Pack — Origin and Boundaries

## Why this pack exists

This workflow was created after comparing the existing idea workflow and Goal Prompt Pack. The key user requirement was not just “make a better goal prompt”; it was:

> The UI step has to be completed before building the app, so the first implementation already looks like the intended product. After build, work should be bug fixes, fidelity corrections, or new features — not a full UI redesign.

## Boundary with adjacent skills

- `idea-superpowers-suite` owns broad idea/product development when the UI-first build gate is not mandatory.
- `idea-to-ui-design-brief` owns focused UI design briefs or UI redesigns.
- `goal-prompt-pack` owns standalone/plug-in autonomous goal prompts.
- `blueprint-prompt-pack` owns the stricter combined flow where UI spec, mockups, selected direction, written UI requirements, and a UI build gate must happen before implementation planning or final goal execution.

## Durable workflow lesson

For UI-bearing apps where visual quality matters, do not treat UI as late polish. Put the UI loop before implementation planning:

```text
product brief → UI spec → mockup prompts → selected mockups → final UI requirements → UI build gate → implementation spec → GOAL_PACK.md
```

## Build-agent instruction pattern

The final build goal should explicitly tell the coding agent:

- the selected UI is pre-approved;
- do not redesign, simplify, merge screens, or replace it with generic patterns;
- implement required screens, inputs, actions, and states;
- capture screenshots;
- compare screenshots against selected mockups and written UI requirements;
- perform one focused UI fidelity correction pass before finalizing.

## Anti-duplication rule

Do not duplicate the entire product/UI spec inside every artifact. Preserve source-of-truth boundaries:

- product behavior: product design brief;
- final UI: final UI requirements plus selected mockups;
- technical plan: implementation spec;
- autonomous execution: `GOAL_PACK.md`.

Later artifacts may summarize and operationalize earlier artifacts, but should not silently redefine them.

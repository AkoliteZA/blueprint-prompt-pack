# <App Name> Goal Pack

Verdict: READY FOR GOAL BUILD | READY AFTER MOCKUPS | READY WITH ASSUMPTIONS | NEEDS PRODUCT CLARIFICATION | NEEDS UI DECISION | NOT READY
Target executor: Codex Goal Mode | Hermes | Generic coding agent
Mode: UI-approved | Text-only UI | Image-backed

## 1. Product Summary

## 2. Final UI Requirements

Source: `../03-ui-mockup-pack/final-ui-requirements.md`

## 3. Mockup References

- Attach or reference selected mockups from `../03-ui-mockup-pack/selected-mockups/`.

## 4. Implementation Requirements

## 5. Acceptance Criteria

## 6. Verification Requirements

- Run the required test/build/lint commands.
- Capture screenshots for required screens.
- Compare screenshots against selected mockups and written UI requirements.
- Perform one focused UI fidelity pass before finalizing.

## 7. Blocker and Stop Rules

Stop and report if blocked by missing credentials, dependency failure, unavailable browser/simulator/device, external API limits, ambiguous UI decisions, repeated failing verification, or impossible visual fidelity.

## 8. Compact Codex `/goal` Runner

Keep this section under 4,000 characters for Codex Desktop.

```text
/goal
Build <app name> using the full spec in ./06-goal-pack/GOAL_PACK.md and the selected mockups in ./03-ui-mockup-pack/selected-mockups/.

The UI is pre-approved. Do not redesign, simplify into a generic SaaS/dashboard, merge screens, or add unrelated features. Implement the written product requirements and match the selected UI direction for layout, hierarchy, inputs, actions, states, spacing, density, and visual style.

Priority: product correctness, selected UI fidelity, tests/build verification, polish.

Before finalizing: run required checks, capture screenshots of required screens, compare against mockups and final UI requirements, and do one focused UI fidelity correction pass.

If blocked, stop and report exact blocker, command/error output, what you tried, needed human action, and whether the goal can resume.

Final report: summary, files changed, commands/results, screenshot paths, fidelity review, PASS/PARTIAL/FAIL checklist, known deviations, remaining limitations, next step.
```

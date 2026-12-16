# Implement Skill Progress

## Done

- Added small/standard triage to `SKILL.md`.
- Updated the description to include bug fixes.
- Added a starting baseline and final diff/untracked-file handoff.
- Added two-round limits for audit and review fix cycles.
- Added red-phase exceptions for refactors, migrations, config, infrastructure, and generated artifacts.
- Added cross-layer contracts to the planner handoff.
- Added frontend runtime observation and error-handling guidance.
- Updated auditor/reviewer inputs to include the baseline and diff.
- Updated `implementation-flow.svg` to show triage and capped review loops.
- Closed follow-up handoff gaps: cross-layer contracts reach test authors and implementers; small changes explicitly skip planning; dirty baseline changes are excluded from review; non-red-first verification is assigned to implementers.
- Made the SVG show triage as a visible fork and separated the two review-loop return paths.
- Improved workflow-diagram spacing, card padding, connector routing, and canvas size; verified the flow against the skill and agent prompts, then rendered and reviewed the SVG.
- Fixed small-path step list to include baseline (1) and close-out (8); added inline acceptance criteria for small tasks and mid-flight reclassification to standard.
- Added model-diversity preference for auditor/reviewer roles when cost is comparable.
- Required a failing regression test before implementer fixes for behavioral defects found in audit/review.
- Added security/performance review lenses (input validation, auth, secrets, injection, unbounded work, N+1) to the reviewer prompt.
- Scoped auditor/reviewer exploration to the diff plus touched files and direct dependencies, and limited their handoffs to findings only.

## In Progress

- None.

## Next

- Consider the client-work/Later recommendations only after real use demonstrates a need.

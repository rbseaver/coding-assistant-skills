---
name: implement
description: Implement apps, features, and bug fixes through a plan-first, test-driven workflow with separate implementation, adversarial test-audit, and code-review agents. Scales down for small changes. Use when asked to create an application, implement a feature, fix a bug, or make a substantial change.
---

# Implement

Coordinate app and feature work as a plan-first workflow with explicit handoffs. Keep the product requirements central, follow the repository's existing conventions, and make the smallest complete change.

## Task input

Task: $ARGUMENTS

Treat supplied arguments as the task brief. If no arguments are supplied, use the user's surrounding request; if there is no clear task, ask what they want implemented.

![Implementation workflow: discovery, planning, test-first implementation, adversarial test audit, and independent review](implementation-flow.svg)

## Triage

Classify the task before starting and state the classification and reason in one line. The user may override the classification.

- **Small**: one clear behavior or bug fix that does not require cross-layer contracts or consequential planning. Skip the planner and use steps 1, 3, 4, 7, and 8: the test author writes the focused repro/characterization test, the implementer makes the fix, and a reviewer checks it in a fresh context. The orchestrator states two or three acceptance criteria inline before handing off, since the planner who normally writes them is skipped. Run the adversarial test auditor only if the reviewer identifies weak coverage.
- **Standard**: a new app or feature, a multi-slice change, cross-layer work, or behavior with meaningful ambiguity or architectural risk. Use the full workflow below.

If a task classified as small turns out to span layers, grow beyond its slice, or surface material ambiguity, reclassify it as standard and run the workflow from planning onward.

## Portability and delegation

- Read the project's `AGENTS.md`, README, and relevant code before planning. Respect project instructions and existing architecture.
- Before planning, discover project-level skills and agent definitions. Check relevant conventional locations such as `.agents/skills/`, `.agents/agents/`, `.github/skills/`, `.github/agents/`, `.claude/skills/`, and `.claude/agents/`, plus any locations documented by the project. Also inspect applicable `AGENTS.md` files.
- Use relevant project-level skills and agents alongside this global workflow; follow their scopes and avoid duplicating a role they already provide.
- If the project has no `AGENTS.md`, skills, or agent definitions, ask whether the user wants a project-root `AGENTS.md` summarizing the observed architecture and tech stack. Do not create it unless the user agrees. If approved, inspect the repository, record only verifiable details, and keep the summary concise. If an `AGENTS.md` already exists, do not overwrite it; continue with its guidance.
- Agent prompts live in this skill's `agents/` directory. Load the relevant prompt and pass it the stated inputs; use the host assistant's native subagent/agent mechanism when available.
- Give each role a separate context. Do not pass implementer explanations, chat history, or prior agent conclusions to the final test auditor or reviewer. They may inspect the repository and final changes directly.
- If native subagents are unavailable, use separate fresh sessions with the role prompt where possible. Do not claim independent review if the host cannot provide context isolation; tell the user and offer a transparent same-context check instead.
- Do not assume frontend and backend work should be parallel. Parallelize only when file ownership is clearly disjoint and the host supports safe shared-worktree coordination; otherwise run those implementation roles sequentially.
- Keep user approval for consequential product or architecture choices. Ask a concise question when requirements cannot be resolved from the request and repository.

## Model selection (best-effort)

- When the host supports model selection and exposes reliable cost/capability choices, prefer the least costly model likely to complete each role accurately. Use a more capable model only when the task's complexity or risk warrants it, or the current model cannot make progress.
- For the adversarial test auditor and reviewer, prefer a different model from the one used for implementation when the host allows it and the cost is comparable; model diversity widens blind-spot coverage.
- If model selection is unsupported, unavailable, or unclear, continue with the model already in use. Do not retry selection, block the workflow, or invent provider-specific model IDs or settings.
- Treat model choice as an optional host capability, not a requirement for using this skill.

## Workflow

1. **Discover.** Triage the task, then follow the project discovery rules in **Portability and delegation**. Record the starting baseline before editing: the current `HEAD` SHA or branch, whether the worktree was already dirty, the initial diff against that base, and the existing dirty/untracked file set. Preserve baseline content for any pre-existing untracked files the task changes. Give the audit and review the baseline and final diffs plus the untracked-file list. Treat paths in the baseline dirty set as out of scope unless this task explicitly changes them; for paths it changes, review only this task's changes, not pre-existing edits.
2. **Plan.** Run `agents/planner.md` with the user request and repository context, including any relevant project-level skills or agents. Resolve material ambiguities before implementation. Turn the plan into small behavior-focused slices and acceptance criteria.
3. **Write a failing test.** For each slice, run `agents/test-author.md` with the request, relevant acceptance criteria, and repository context. The agent edits tests only and demonstrates that the new test fails for the intended missing behavior. If the test fails for setup or unrelated reasons, diagnose that before handing off.
4. **Implement.** Give the implementer only the relevant requirements, acceptance criteria, the agreed cross-layer contract where applicable, and the red-test or verification handoff. Use `agents/frontend-implementer.md`, `agents/backend-implementer.md`, or both, according to the code boundary. The implementer changes production code to make the test pass, or runs the scripted/manual verification when no practical automated test applies; it must not weaken or remove tests.
5. **Repeat by slice.** Continue test-author → implementer handoffs until the planned behavior is complete. Keep the worktree and handoff clear; do not ask agents to edit overlapping files concurrently.
6. **Adversarial test audit.** Start a fresh context using `agents/adversarial-test-auditor.md`. Provide the original request, acceptance criteria, baseline and final diffs, untracked-file list, and repository path, but no implementation summary or prior agent messages. This agent examines the completed tests, adds or improves focused tests for gaps, and reruns the relevant suite. If stronger tests reveal a product defect, hand the defect and failing test to an implementer, then rerun the audit and re-audit in a fresh context.
7. **Independent code review.** Start another fresh context using `agents/adversarial-reviewer.md`. Provide the original request, acceptance criteria, baseline and final diffs, untracked-file list, and repository path only. The reviewer is read-only and reports actionable findings; it must not receive the implementer's rationale or the test auditor's conclusions.
8. **Close out.** Integrate actionable findings, run the smallest relevant final checks, and report what changed, test results, unresolved findings, and anything blocked. Do not claim a check passed unless it ran successfully.

**Red-phase escape hatch**

- **Behavior-preserving refactors:** write or confirm characterization tests that pass before the change and remain green after it. Do not manufacture a red phase.
- **Migrations, configuration, infrastructure, or generated artifacts without a practical automated test:** the test author states why red-first testing does not apply and defines a scripted or manual verification with its expected result. The implementer runs that verification and reports the observed result; do not manufacture a red test.

## Handoff rules

- A test author owns test files for its slice; an implementer owns production code. If a necessary test-fixture change crosses that boundary, explain the need in the handoff rather than silently changing responsibilities.
- Tests describe observable behavior, not a preferred internal implementation. Confirm the red result is caused by the missing behavior, not a broken test harness.
- The final test auditor may edit tests only. It must not change production code or make tests pass by weakening expectations.
- The reviewer is read-only. Report findings with severity, file and line, concrete evidence, and impact. Do not make speculative findings or report style preferences as defects.
- When a test audit or review uncovers a behavioral defect, have the test author add a failing regression test first, then route the fix to an implementer and rerun affected checks. For non-behavioral findings (migrations, config, generated artifacts), hand off the scripted or manual verification instead. Then re-audit or re-review in a fresh context. Allow at most two fix-and-re-review rounds per stage; if findings remain after that, stop and report them openly instead of continuing indefinitely.
- Do not commit, push, release, or perform destructive actions unless the user explicitly asks.

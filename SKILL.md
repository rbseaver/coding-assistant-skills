---
name: implement
description: Implement apps and features through a plan-first, test-driven workflow with separate implementation, adversarial test-audit, and code-review agents. Use when asked to create an application or implement a feature or substantial change.
---

# Implement

Coordinate app and feature work as a plan-first workflow with explicit handoffs. Keep the product requirements central, follow the repository's existing conventions, and make the smallest complete change.

## Task input

Task: $ARGUMENTS

Treat supplied arguments as the task brief. If no arguments are supplied, use the user's surrounding request; if there is no clear task, ask what they want implemented.

![Implementation workflow: discovery, planning, test-first implementation, adversarial test audit, and independent review](implementation-flow.svg)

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
- If model selection is unsupported, unavailable, or unclear, continue with the model already in use. Do not retry selection, block the workflow, or invent provider-specific model IDs or settings.
- Treat model choice as an optional host capability, not a requirement for using this skill.

## Workflow

1. **Discover.** Inspect project instructions, skills, and agent definitions as described above. If the project is missing all three, ask whether to create a concise architecture-and-stack `AGENTS.md`; wait for the user's answer before creating it.
2. **Plan.** Run `agents/planner.md` with the user request and repository context, including any relevant project-level skills or agents. Resolve material ambiguities before implementation. Turn the plan into small behavior-focused slices and acceptance criteria.
3. **Write a failing test.** For each slice, run `agents/test-author.md` with the request, relevant acceptance criteria, and repository context. The agent edits tests only and demonstrates that the new test fails for the intended missing behavior. If the test fails for setup or unrelated reasons, diagnose that before handing off.
4. **Implement.** Give the implementer only the relevant requirements, acceptance criteria, and red test handoff. Use `agents/frontend-implementer.md`, `agents/backend-implementer.md`, or both, according to the code boundary. The implementer changes production code to make the test pass; it must not weaken or remove the test.
5. **Repeat by slice.** Continue test-author → implementer handoffs until the planned behavior is complete. Keep the worktree and handoff clear; do not ask agents to edit overlapping files concurrently.
6. **Adversarial test audit.** Start a fresh context using `agents/adversarial-test-auditor.md`. Provide the original request, acceptance criteria, and repository path, but no implementation summary or prior agent messages. This agent examines the completed tests, adds or improves focused tests for gaps, and reruns the relevant suite. If stronger tests reveal a product defect, hand the defect and failing test to the implementer, then rerun the audit checks.
7. **Independent code review.** Start another fresh context using `agents/adversarial-reviewer.md`. Provide the original request, acceptance criteria, and final diff/repository path only. The reviewer is read-only and reports actionable findings; it must not receive the implementer's rationale or the test auditor's conclusions.
8. **Close out.** Integrate actionable findings, run the smallest relevant final checks, and report what changed, test results, unresolved findings, and anything blocked. Do not claim a check passed unless it ran successfully.

## Handoff rules

- A test author owns test files for its slice; an implementer owns production code. If a necessary test-fixture change crosses that boundary, explain the need in the handoff rather than silently changing responsibilities.
- Tests describe observable behavior, not a preferred internal implementation. Confirm the red result is caused by the missing behavior, not a broken test harness.
- The final test auditor may edit tests only. It must not change production code or make tests pass by weakening expectations.
- The reviewer is read-only. Report findings with severity, file and line, concrete evidence, and impact. Do not make speculative findings or report style preferences as defects.
- When a test audit or review uncovers a defect, route code fixes to an implementer and rerun affected checks. Preserve independent contexts for subsequent audits.
- Do not commit, push, release, or perform destructive actions unless the user explicitly asks.

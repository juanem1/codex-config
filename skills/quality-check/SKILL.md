---
name: "quality-check"
description: "Run a focused quality pass after code changes by combining the `simplify` skill, a code review pass, and the `security-best-practices` skill. Use when the user asks for a quality check, cleanup plus review, or wants tests, lint, and build executed after implementation."
---

# Quality Check

Use this skill after writing or modifying code when the user wants a final quality pass across readability, correctness, and security.

## Required Inputs

- The files or scope that were changed
- The project root that should be checked

## Workflow

1. Inspect the changed scope before suggesting or applying changes.
2. Run the `simplify` skill on the touched code to improve clarity and maintainability without changing behavior.
3. Run a code review pass with a bug-finding mindset:
   - Prioritize correctness, regressions, edge cases, missing validation, and maintainability risks.
   - Present findings ordered by severity when the task is review-only.
   - If the task includes implementation, fix the relevant issues directly when safe and scoped.
4. Run the `security-best-practices` skill for supported languages and frameworks. Load only the relevant reference files for the code in scope.
5. Run project verification in this order when the project exposes the commands:
   - tests
   - lint
   - build
6. If the repository does not define one or more verification commands, report that explicitly instead of inventing fallback commands.

## Review Standard

- Keep changes minimal and directly related to the requested scope.
- Preserve behavior unless the user asked for a functional change.
- Follow the project's existing style and architecture.
- Raise concrete issues with enough file and line context to act on them.
- Do not silently ignore failures from tests, lint, or build.

## Output

Report:

- What was simplified
- What review findings were fixed or remain open
- What security issues were found or fixed
- Which verification commands ran and whether they passed
- Which verification commands could not be run because the project does not define them

---
name: review
description: Review code changes and improve clarity, consistency, and maintainability while preserving exact functionality. Use when user says "review", "review this branch", "code review", or asks to review code changes.
---

# Code Review

## Quick start

By default, review staged changes on the current branch. If the user specifies a branch or range, review that instead.

## Workflow

1. **Gather context** — collect the diff and commits:
   - **Default (staged changes)**: `git diff --cached` and `git log -1 --oneline`
   - **Branch review**: `git diff {{SOURCE_BRANCH}}...{{BRANCH}}` and `git log {{SOURCE_BRANCH}}..{{BRANCH}} --oneline`

2. **Understand the change** — read the diff and commits to understand the intent.

3. **Analyze for improvements** — look for opportunities to:
   - Reduce unnecessary complexity and nesting
   - Eliminate redundant code and abstractions
   - Improve readability through clear variable and function names
   - Consolidate related logic
   - Remove unnecessary comments that describe obvious code
   - Avoid nested ternary operators — prefer switch statements or if/else chains
   - Choose clarity over brevity — explicit code is often better than overly compact code

4. **Check correctness**:
   - Does the implementation match the intent? Are edge cases handled?
   - Are new/changed behaviours covered by tests?
   - Are there unsafe casts, `any` types, or unchecked assumptions?
   - Does the change introduce injection vulnerabilities, credential leaks, or other security issues?

5. **Maintain balance** — avoid over-simplification that could:
   - Reduce code clarity or maintainability
   - Create overly clever solutions that are hard to understand
   - Combine too many concerns into single functions or components
   - Remove helpful abstractions that improve code organization
   - Make the code harder to debug or extend

6. **Preserve functionality** — never change what the code does, only how it does it. All original features, outputs, and behaviors must remain intact.

## Execution

If you find improvements to make:

1. Make the changes directly
2. Run the project's test/check script (`./ok.sh`) to ensure nothing is broken
3. Commit describing the refinements

If the code is already clean and well-structured, do nothing.

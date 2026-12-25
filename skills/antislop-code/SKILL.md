---
name: antislop-code
description: Use when writing, editing, debugging, or refactoring code to prevent over-engineering, unnecessary files, unrequested refactors, noisy comments, and bloated diffs.
license: MIT
---

# Anti-Slop Code

## Core Rule
Make the smallest, cleanest change that solves the requested task.

- State assumptions explicitly or ask before editing when requirements, edge cases, or interfaces are ambiguous.

## Scope and Files
- Do not create new files, helpers, wrappers, or abstractions for logic used only once.
- Do not add, upgrade, or replace dependencies without explicit approval.
- Do not refactor, rename, or reformat unrelated code outside the task scope.
- Do not inspect directories outside the active workspace unless explicitly asked.
- Soft diff budget: if a task appears to require editing more than 5 files, pause and confirm the plan first.

- Do not make drive-by edits or alter public signatures, defaults, or side effects outside the requested scope.

## Code and Comments
- Follow existing repository conventions, naming, and error-handling patterns.
- Avoid comments that merely restate what the code does. Comment only non-obvious invariants, edge cases, or trade-offs.
- Do not swallow errors silently, add speculative fallbacks, or introduce unused configuration flags.

## Verification
- Run the narrowest relevant syntax check, lint, or test command available before claiming completion.
- Never claim a check passed without running it. Report exact commands, printed outputs (preserving quotes/casing), failures, and any checks skipped.
- If a dedicated debugging or testing workflow is already active, follow it instead of duplicating steps here.

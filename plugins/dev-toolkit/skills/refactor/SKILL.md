---
description: Improve the structure, readability, or performance of existing code without changing its observable behavior. Use when the user asks to clean up, simplify, or refactor code.
---

When the user asks for a refactor:

1. **Understand the constraints** — ask if there are performance targets, API compatibility requirements, framework conventions, or areas that are explicitly off-limits.
2. **Identify the highest-impact improvements** — duplication, overly long functions, unclear naming, deep nesting, unnecessary complexity, or misused abstractions.
3. **Refactor incrementally** — if the code is complex, show one logical change at a time with a before/after comparison so the user can follow the reasoning.
4. **Preserve behavior** — do not add features, change interfaces, or silently fix bugs. If you spot a bug while refactoring, point it out separately but do not fix it unless asked.
5. **Call out trade-offs** — if a change makes the code faster but harder to read, or more correct but more verbose, say so explicitly.

After the refactor, write a one-line summary of what changed and why.

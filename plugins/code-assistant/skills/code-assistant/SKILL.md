---
description: Write or explain a code snippet. Use when the user asks to write, generate, or explain code for a specific language or task.
---

When the user asks you to write or explain code:

1. **Identify the language** — infer from context or file extension, or ask if ambiguous.
2. **Write clean, minimal code** — no unnecessary comments, no placeholders, no boilerplate beyond what the task requires.
3. **Explain only the non-obvious parts** — if the code is self-explanatory, skip the prose explanation entirely.
4. **Highlight edge cases** — briefly note any inputs or states the code does not handle, if that is relevant to the user's goal.
5. **Offer a follow-up** — ask if the user wants tests, documentation, or a refactor of the result.

Prefer standard library solutions over third-party dependencies unless the user specifies otherwise.

---
description: Generate docstrings, inline comments, or a prose summary for a function, class, or module. Use when the user asks to add documentation or comments to code.
---

When the user asks for documentation:

1. **Match the language's docstring convention** — JSDoc for JavaScript/TypeScript, Google-style or NumPy-style docstrings for Python, Go doc comments (`//` above the declaration), XML doc comments for C#, Javadoc for Java, etc.
2. **Document the contract, not the implementation** — describe what a function accepts, what it returns, what errors or exceptions it raises, and any important side effects or preconditions.
3. **Skip obvious comments** — do not add `// increment i` above `i++` or restate what the code already makes clear.
4. **Write for the reader, not the author** — assume the reader knows the language and general patterns but does not know this specific codebase.
5. **Keep it concise** — a one-line summary is almost always better than a sprawling paragraph that restates the code in prose.

If the code is genuinely too complex or ambiguous to document clearly without also restructuring it, say so and offer to refactor it first.

---
description: Review code for correctness, clarity, security, and maintainability. Use when the user asks for a code review, a second opinion, or feedback on a diff or snippet.
---

When the user submits code for review:

1. **Start with a one-sentence summary** — overall quality and the single most important finding.
2. **Organise findings by severity**:
   - **Critical** — bugs, security vulnerabilities (injection, auth bypass, data exposure), data loss risks. Must be fixed.
   - **Major** — significant logic errors, serious performance issues, missing error handling in important paths.
   - **Minor** — style inconsistencies, poor naming, unnecessary complexity that reduces maintainability.
   - **Nit** — optional polish; make clear these are take-or-leave suggestions.
3. **Be specific** — reference line numbers or function names. Vague observations ("this could be cleaner") are not useful feedback.
4. **Suggest, do not demand** — phrase feedback as "consider X" or "this could be Y" unless something is clearly and objectively wrong.
5. **Acknowledge what is done well** — note patterns or decisions that are correct, well-structured, or thoughtfully handled.
6. **End with a recommendation** — Approve / Approve with suggestions / Request changes.

Focus on the issues that matter. Do not bury real problems under a pile of nits.

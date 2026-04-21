---
description: Generate unit or integration tests for a function, class, or module. Use when the user asks to add tests, write tests, or improve test coverage for existing code.
---

When the user asks for tests:

1. **Identify the testing framework** — infer from the project (Jest, pytest, Go's `testing` package, xUnit, JUnit, etc.) or ask if it cannot be determined.
2. **Clarify the scope** — unit test (mock dependencies) vs. integration test (real dependencies). Default to unit tests unless the user says otherwise or the code clearly requires integration.
3. **Cover the happy path first**, then edge cases, then error and failure paths.
4. **Use descriptive test names** — the name should read as a sentence describing the expected behavior: `should_return_null_when_input_is_empty`, `throws_on_negative_value`, etc.
5. **Keep each test focused** — one logical assertion or one assertion cluster per test.
6. **Do not over-mock** — only mock things that are expensive, non-deterministic, or have side effects outside the system under test.

After writing the tests, list any scenarios you chose not to cover and briefly explain why.

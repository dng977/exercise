# Copilot Instructions — 60-Minute Live Engineering Session

## Context & Goal
This is a time-boxed, production-minded engineering task. Prioritize working, verifiable, cleanly structured software over premature abstractions or boilerplate.


## Workflow & Diff Discipline
- **Plan first, then implement in small steps.** When asked for a feature, propose a brief 3–5 bullet plan before editing multiple files.
- **Keep diffs tight and readable.** Modify only what is needed for the current step; never refactor unrelated code unprompted.
- **No silent assumptions.** If requirements or edge cases are ambiguous, list the assumption explicitly in 1–2 lines before writing code.
- **Do not add heavy dependencies** when the standard library or existing dependencies solve the problem cleanly.

## Engineering & Code Quality Standards
- **Fail fast and explicitly.** Validate inputs at boundaries. Never swallow exceptions, catch bare `Exception` silently, or return `null` where an empty collection, `Optional`, or explicit error is clearer.
- **Keep architecture flat and pragmatic.** Avoid unnecessary interfaces with a single implementation, deep inheritance hierarchies, or boilerplate DTO layers unless the task requires them.
- **Deterministic & reproducible.** Avoid relying on system time, random values, or external network calls inside core business logic—inject clocks, ID generators, or clients so logic stays easily testable.
- **Explicit resource management.** Always use `try-with-resources` (or equivalent) for I/O, streams, and DB connections.

## Privacy & Data-Handling (Healthcare / On-Premise Mindset)
- **Never log sensitive payloads or PII** (names, IDs, raw medical/clinical text, tokens, or secrets) in application logs or exception messages. Log only safe metadata (IDs, counts, status, latency).
- **Treat all external input as untrusted.** Handle malformed data, empty inputs, encoding issues (UTF-8 / Cyrillic), and boundary values gracefully.

## Testing Standards
- Write focused, high-signal tests for **core logic and real edge cases** (null/empty inputs, malformed records, boundary conditions, idempotency, Unicode/Cyrillic text).
- **Avoid over-mocking.** Prefer real objects, in-memory DBs, or temp files over mocking every collaborator.
- Every bug fix or edge case must have a corresponding test that verifies the behavior.

## Response Style
- Be concise and direct. Skip filler explanations.
- When running or suggesting commands, provide exact, copy-pasteable shell commands to build and run tests.
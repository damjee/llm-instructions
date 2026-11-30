---
name: decoupled-error-assertions
description: Design and review assertions of error conditions without coupling tests to error details beyond explicit specifications. Use when writing, refactoring, or reviewing tests that assert error conditions.
---

# Decoupled Error Assertions

## Philosophy

A hallmark of clean code is explicitly signaling errors rather than silently returning null, zero, or other proxy failure values. Tests that assert error conditions should do so without introducing coupling to error structure, payload, wording, or validation order unless explicitly required by the specification.

## Procedure

### NEST Checklist

Trace each operation’s failure assertion through expected values and helpers. Check it against the explicit specification. Review standalone diagnostic-formatting contracts separately.

1. **Necessity** — Check only specified behavior.
2. **Economy** — Preserve specified distinctions: check occurrence for rejection alone, classification for a required reason, and details only when required.
3. **Sequence Independence** — Assert validation order only when specified.
4. **Targeted Refactoring** — Refactor only assertions; preserve inputs and execution.

### Assertion Levels

Choose the first level that proves the requirement. Add checks only for further requirements.

**Occurrence → Classification → Abstract Details → Concrete Details**

1. **Occurrence** — Check the explicit failure signal.
2. **Classification** — Match the required failure type or category.
3. **Abstract Details** — Check required presence or type, or compare against a named constant from a helper module.
4. **Concrete Details** — Compare required values directly.

## Examples

| Specification | Coupled assertion | Decoupled assertion |
| --- | --- | --- |
| Reject an out-of-range value. | `assert isType(result.error, RangeError)` | `assert isFailure(result)` |
| Unauthorized access must return an AuthorizationError. | `assert isType(result.error, AuthorizationError)`<br>`assert result.error.message == "Access denied"` | `assert isType(result.error, AuthorizationError)` |
| An upload exceeding the size limit must return an error with the standard file-too-large message for the user. | `assert isFailure(result)`<br>`assert result.error.message == "File is too large"` | `assert isFailure(result)`<br>`assert result.error.message == ErrorMessages.FILE_TOO_LARGE` |

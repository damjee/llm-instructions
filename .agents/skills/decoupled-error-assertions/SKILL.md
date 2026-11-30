---
name: decoupled-error-assertions
description: Design and review assertions of error conditions without coupling tests to error details beyond explicit specifications. Use when writing, refactoring, or reviewing tests that assert error conditions.
---

# Decoupled Error Assertions

## Philosophy

A hallmark of clean code is explicitly signaling errors rather than silently returning null, zero, or other proxy failure values. Tests that assert error conditions should do so without introducing coupling to error structure, payload, wording, or validation order unless explicitly required by the specification.

## Procedure

When writing, reviewing, or refactoring assertions of error conditions, use the [NEST Checklist](#nest-checklist) with the [KISS Error Hierarchy](#kiss-error-hierarchy).

### NEST Checklist

Evaluate each error assertion against the explicit specification:

1. **Necessity** — Is the assertion required?
2. **Economy** — Is it the least specific assertion that satisfies the requirement?
3. **Sequence Independence** — Is it independent of validation order unless explicitly required?
4. **Targeted Refactoring** — If any preceding check fails, refactor only the assertions.

### KISS Error Hierarchy

Prefer the simplest assertion type in the following hierarchy. Increase specificity only when explicitly required:

**Occurrence → Classification → Generic Details → Specific Details**

1. **Occurrence** — Assert that an error occurred using type or object validation, without checking its classification or details.
2. **Classification** — Assert that the error belongs to a specific error type, class, or category without checking its details.
3. **Generic Details** — Assert the presence or type of an error detail without checking its specific value. Prefer a helper module and named constants when validating messages.
4. **Specific Details** — Assert specific values within an error message or payload.

## Examples

In the following pseudocode, `isFailure(result)` checks the operation's explicit failure signal. Keep test inputs and execution unchanged.

| Specification | Coupled assertion | Decoupled assertion |
| --- | --- | --- |
| Reject a value that is both invalid and out of range; no validation priority specified. | `assert result.error is RangeError` | `assert isFailure(result)` |
| Provide an error message of type string. | `assert result.error.message == "Too high"` | `assert isString(result.error.message)` |
| Report the specified error code. | `assert result.error == { code: LIMIT_EXCEEDED, message: "Too high" }` | `assert result.error.code == LIMIT_EXCEEDED` |

## Code Smells

- Full error-object comparisons or snapshots.
- Literal, substring, or regex matching of diagnostic messages.
- Assertions about which error wins or the order of internal validator calls.

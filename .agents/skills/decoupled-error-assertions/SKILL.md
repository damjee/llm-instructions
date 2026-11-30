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

Trace what each error assertion constrains through its expected values and helpers. Evaluate each constraint against the explicit specification:

1. **Necessity** — Is the assertion required?
2. **Economy** — Preserve the distinctions the specification makes between outcomes. If it distinguishes categories of failure, assert the relevant classification; if rejection alone satisfies it, assert occurrence. Keep details only where they distinguish a specified outcome.
3. **Sequence Independence** — Is it independent of validation order unless explicitly required?
4. **Targeted Refactoring** — If any preceding check fails, refactor only the assertions.

### KISS Error Hierarchy

Prefer the simplest assertion type in the following hierarchy. Increase specificity only when explicitly required:

**Occurrence → Classification → Abstract Details → Concrete Details**

1. **Occurrence** — Assert that an error occurred using type or object validation, without checking its classification or details.
2. **Classification** — Assert that the error belongs to a specific error type, class, or category without checking its details.
3. **Abstract Details** — Assert the presence or type of required error details, or validate their values indirectly through named constants defined in a helper module.
4. **Concrete Details** — Assert required error detail values directly.

## Examples

In the following pseudocode, `isFailure(result)` checks the operation's explicit failure signal. Keep test inputs and execution unchanged.

| Specification | Coupled assertion | Decoupled assertion |
| --- | --- | --- |
| Reject an out-of-range value. | `assert isType(result.error, RangeError)` | `assert isFailure(result)` |
| Unauthorized access must return an AuthorizationError. | `assert isType(result.error, AuthorizationError)`<br>`assert result.error.message == "Access denied"` | `assert isType(result.error, AuthorizationError)` |
| An upload exceeding the size limit must return an error with the standard file-too-large message for the user. | `assert isFailure(result)`<br>`assert result.error.message == "File is too large"` | `assert isFailure(result)`<br>`assert result.error.message == ErrorMessages.FILE_TOO_LARGE` |

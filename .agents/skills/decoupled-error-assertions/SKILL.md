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

**Occurrence → Classification → Abstract Details → Concrete Details**

1. **Occurrence** — Assert that an error occurred using type or object validation, without checking its classification or details.
2. **Classification** — Assert that the error belongs to a specific error type, class, or category without checking its details.
3. **Abstract Details** — Assert the presence or type of required error details, or validate their values indirectly through named constants defined in a helper module.
4. **Concrete Details** — Assert required error detail values directly.

## Examples

In the following pseudocode, `isFailure(result)` checks the operation's explicit failure signal. Keep test inputs and execution unchanged.

### Occurrence

Specification: Reject an out-of-range value.

```text
Coupled:
    assert isType(result.error, RangeError)

Decoupled:
    assert isFailure(result)
```

### Classification

Specification: Unauthorized access must return an AuthorizationError.

```text
Coupled:
    assert isType(result.error, AuthorizationError)
    assert result.error.message == "Access denied"

Decoupled:
    assert isType(result.error, AuthorizationError)
```

### Abstract Details

Specification: Return the prescribed invalid-input error message. Define the expected message as `ErrorMessages.INVALID_INPUT` in a helper module.

```text
Coupled:
    assert isFailure(result)
    assert result.error.message == "Invalid input"

Decoupled:
    assert isFailure(result)
    assert result.error.message == ErrorMessages.INVALID_INPUT
```

## Code Smells

- Full error-object comparisons or snapshots.
- Literal, substring, or regex matching of diagnostic messages.
- Assertions about which error wins or the order of internal validator calls.

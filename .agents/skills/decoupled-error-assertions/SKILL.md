---
name: decoupled-error-assertions
description: Design and review assertions of error conditions without coupling tests to error details beyond explicit specifications. Use when writing, refactoring, or reviewing tests that assert error conditions.
---

# Decoupled Error Assertions

## Philosophy

A hallmark of clean code is explicitly signaling errors rather than silently returning null, zero, or other proxy failure values. Tests that assert error conditions should do so without introducing coupling to error structure, payload, wording, or validation order unless explicitly required by the specification.

## Procedure

When writing, reviewing, or refactoring assertions of error conditions use the NEST checklist with the [KISS Error Hierarchy](#kiss-error-hierarchy):

### NEST Checklist
Ask each of the following with respect to the error asseration and the explicit specification

1. Nessisary - is it required?
2. Economy - is it as simple as possible?
3. Sequence Independent - is it indifferent to validation call order? For example, if a value is both out of range and invalid, the test should not fail because it returned an invalid error instead of an out-of-range error.
4. Targeted - If the above checks fail, refactors are restricted to assertation test sections.

### KISS Error Hierarchy

Prefer the simplest assertion type out the following list of increasing specificity. Each level increases coupling, increase only when explicitly required:

**Occurrence → Classification → Generic Details → Specific Details**

1. **Occurrence** — Assert that an error occurred using type or object validation, without checking its classification or details.
2. **Classification** — Assert that the error belongs to a specific error type, class, or category without checking its details.
3. **Generic Details** — Assert the presence or type of an error detail without checking its specific value. Preferably using a helper module and named constants if validating messages.
4. **Specific Details** — Assert specific values within an error message or payload.
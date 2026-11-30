---
name: decoupled-error-assertions
description: Design and review assertions of error conditions without coupling tests to error details beyond explicit specifications. Use when writing, refactoring, or reviewing tests that assert error conditions.
---

# Decoupled Error Assertions

## Philosophy

A hallmark of clean code is explicitly signaling errors rather than silently returning null, zero, or other proxy failure values. Tests that assert error conditions should do so without introducing coupling to error structure, payload, wording, or validation order unless explicitly required by the specification.

## Procedure

When writing, reviewing, or refactoring assertions of error conditions, use the [KISS Error Hierarchy](#kiss-error-hierarchy) to select the least specific assertation that satisfies the explicit requirements of the specification.

Validate the specific assertion does not create unintended coupling to call order. For example, if a value is both out of range and invalid, the test should not fail because it returned an invalid error instead of an out-of-range error.

- Asserting the least specific error object required can reduce such coupling.

If validations fail, refactor the assertions only to resolve.

### KISS Error Hierarchy

Prefer the simplest assertion type out the following list of increasing specificity:

**Occurrence → Classification → Generic Details → Specific Details**

1. **Occurrence** — Assert that an error occurred using type or object validation, without checking its classification or details.
2. **Classification** — Assert that the error belongs to a specific error type, class, or category without checking its details.
3. **Generic Details** — Assert the presence or type of an error detail without checking its specific value. Preferably using a helper module and named constants if validating messages.
4. **Specific Details** — Assert specific values within an error message or payload.

Each level increases coupling increase only when explicitly rquired.

## Examples

Pseudocode below uses `isFailure` to check the operation's explicit failure signal, not an empty value or an unrelated crash.

```text
# The specification requires rejection, not a particular error object.
result = submit(validRequest with amount above limit)
coupled:   assert result.error == { type: "RangeError", max: 100, message: "Too high" }
decoupled: assert isFailure(result)

# The specification promises a stable code, not the text of the diagnostic.
result = submit(validRequest with amount above limit)
coupled:   assert result.error.message contains "Too high"
decoupled: assert isFailure(result)
           assert result.error.code == "LIMIT_EXCEEDED"

# Both invalid inputs must be rejected; the specification sets no priority.
coupled:   assert submit(request with invalid amount and missing name)
               reports the amount error first
decoupled: one test asserts failure with only the amount invalid
           another test asserts failure with only the name missing
```

## Code smells

- Full error-object equality or snapshots when the test only promises rejection.
- Matching a concrete exception type, variant, or payload field that the specification doesn't guarantee.
- Exact strings, substrings, or regexes that lock in wording, punctuation, or formatting.
- Multiple invalid inputs with an assertion about which error wins or the order errors appear.
- Spies or mocks that assert the order internal validators run instead of the public failure outcome.

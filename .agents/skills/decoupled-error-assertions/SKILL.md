---
name: decoupled-error-assertions
description: Design and review assertions of error conditions without coupling tests to error details beyond explicit specifications. Use when writing, refactoring, or reviewing tests that assert error conditions.
---

# Decoupled Error Assertions

## Philosophy

A hallmark of clean code is explicitly signaling errors rather than silently returning null, zero, or other proxy failure values. Tests that assert error conditions should do so without introducing coupling to error structure, payload, wording, or validation order unless explicitly required by the specification.

## Coupling check

When you identify a test that asserts an error condition, check what must stay the same for the assertion to pass. For each dependency on error structure, payload, wording, or validation order, point to the explicit requirement that guarantees it. Existing code and tests do not establish that requirement. If you can't point to one, assert the public failure signal without that detail. Keep the case otherwise valid so a different failure cannot make the assertion pass.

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

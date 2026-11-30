---
name: decoupled-error-assertions
description: Design and review assertions of error conditions without coupling tests to error details beyond explicit specifications. Use when writing, refactoring, or reviewing tests that assert error conditions.
---

# Decoupled Error Assertions

## Philosophy

A hallmark of clean code is explicitly signaling errors rather than silently returning null, zero, or other proxy failure values. Tests that assert error conditions should do so without introducing coupling to error structure, payload, wording, or validation order unless explicitly required by the specification.

## Procedure

When writing or refactoring code that asserts an error condition do the following:

1. Validate the assertion is free from specific error payload details such as messages
1.0. Use type or object validation to prove an error was returned
1.0.0. Use the least specific error validation required by the specification. IE its okay to check you got an error in most cases instead of checking you got a specific error
1.1. Use generic error types when possible.
1.2. Use specific error types or classes only when explicitly called for in the specification
1.3. If the specification explicitly calls for error message or payload validation prefer to place the message specifics into a helper module and pass them within the code using named constants.

2. Validate the specific assertation does not create unintended coupling to call order. IE if you check a value is out of range but its also invalid and you reject the test because it returned invalid error instead of out of range.
2.1. Asserting the least specific error object required can reduce such coupling

3. If validations fail refactor the assertations only to resolve.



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

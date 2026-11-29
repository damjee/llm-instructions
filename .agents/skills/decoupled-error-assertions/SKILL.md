---
name: decoupled-error-assertions
description: Design and review assertions of error conditions without coupling tests to error details beyond explicit specifications. Use when writing, refactoring, or reviewing tests that assert error conditions.
---

# Decoupled Error Assertions

## Philosophy

A hallmark of clean code is explicitly signaling errors rather than silently returning null, zero, or other proxy failure values. Tests that assert error conditions should do so without introducing coupling to error structure, payload, wording, or validation order unless explicitly required by the specification.

## Procedure

1. **Write the failure contract.** From the specification, identify the operation, the condition that makes it fail, and the explicit failure signal the caller should receive. For each proposed check of error structure, payload, wording, or validation order, point to the requirement that explicitly promises that detail. The current implementation and existing tests are not evidence of a requirement. If the specification is silent on a detail, leave it out of the assertion and flag the gap if a decision is needed.
2. **Isolate the failure condition.** Start with a valid scenario and change one condition. Keep the other inputs and prerequisites valid so a different failure cannot satisfy the test. Combine conditions when the specification explicitly defines their interaction, such as which error takes priority or whether multiple errors are reported.
3. **Assert the signal, then the specified details.** Exercise the operation through its public interface. Check that it reports failure through the expected channel, rather than succeeding, returning a silent proxy value, or failing incidentally. Check only the error details identified in step 1, at the boundary where they're promised. A specified code or field does not make the whole error object or message part of the contract.
4. **Check both directions.** Name a contract violation the test would catch and a change outside the contract it would allow. For example, a test should fail if bad input is accepted or if a specified error code changes, but pass when the wording or validation sequence changes without violating the specification.

## Example

A specification says a request with an amount above the allowed limit must report failure. Start with a valid request, set only the amount above the limit, and assert the explicit failure signal. If the specification also promises that the error includes the allowed maximum, assert that value from the specification. The test still passes if the message is rephrased. A request with both an invalid amount and a missing name tests which error takes priority only if the specification defines that priority.

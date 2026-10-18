---
name: behavioral-test-design
description: Design and review tests as specifications of intended public API behavior. Use when defining behavioral coverage, evaluating API legibility, or checking happy paths, failures, boundaries, arguments, and assertions.
---

# Behavioral Test Design

## Philosophy

Treat tests as executable specifications of intended public API behavior. Derive specifications from requirements, never existing implementation.

## Definition

A **public operation** is one exposed callable entry point: constructor, method, function, RPC endpoint, or equivalent. Chaining or grouping calls never merges operations.

## Review Procedure

### 1. Establish the intended specification

Identify requirements, intended public operations, and expected behaviors. Surface missing requirements before proceeding; do not infer from existing implementation.

### 2. Extract the names-only view

Extract test function names in their **original source order**, preserving relevant enclosing groups. Never sort. Pass only names and groups, not test bodies or implementation.

### 3. Independently validate layout and specifications

Use a fresh-context subagent when supported. Provide **only**:

- Intended requirements and public API specification.
- Ordered test names and groups.
- This skill's layout and behavioral specification criteria.

#### Subagent Validation

**Gate:** Report layout violations and specification gaps. Do not inspect bodies or declare a pass until resolved.

##### Module layout

Keep each public operation's tests contiguous, ordered:

1. **Happy paths:** Each distinct successful behavior.
2. **Failure paths:** Specified unsuccessful, non-error outcomes.
3. **Boundary paths:** Input limits, invalid inputs, expected errors. Assert error types, variants, and meaningful structured fields, not messages unless wording is contractual.

Omit inapplicable categories; never invent tests to fill them. Flag misplaced, interleaved, or misordered tests.

##### Specification coverage

Specify each operation independently with concrete inputs and expected outcomes, covering every distinct behavior and meaningful input variation.

- Every intended operation has a recognizable group.
- Distinct successes, failures, and boundaries are represented.
- Flag missing, redundant, ambiguous, or unrelated specifications.

##### Test names

- Concisely identify the public operation and distinct intended behavior.
- Include only enough detail to distinguish contracts; keep concrete arguments, full outputs, and fixture details in bodies.
- Reject vague names without requiring exhaustive input/output specifications.

Names establish **specification claims**, not concrete argument coverage, expected values, or assertion correctness.

### 4. Validate test bodies

After the names-only review passes, check bodies against requirements and named behaviors:

- Verify tests exercise the named public operation and observable contract.
- Check concrete inputs and independently defined expected outputs or effects.
- Vary meaningful arguments; verify expected differences, invariance, and relevant interactions.
- Check failures and boundaries, including error types, variants, and structured fields.
- Flag weak assertions, implementation-detail tests, and unnecessary duplication.
- Verify plausible defects (ignored arguments, incorrect boundaries) would fail tests.

Distinguish names-only gaps from body-proven defects. **Do not modify code during review.**

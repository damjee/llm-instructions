---
name: change-impact-analysis
description: Analyze and summarize the material downstream effects of software changes.
---

# Change Impact Analysis

## Philosophy

The impact inventory establishes the extent of change propagation. Impact analysis explains the resulting effects on downstream functionality, interfaces, and consumers.

## Inputs

- The change description and diff.
- The identified downstream modules and confirmed dependency relationships.

## Procedure

1. Assess the effect of the change on the identified downstream modules.
2. Group related effects by affected functionality or interface.
3. Compose concise, verified impact statements for materially distinct downstream effects.

## Output

- [Affected component or functionality] — [Resulting effect].

Ground each statement in the diff and confirmed downstream effects.

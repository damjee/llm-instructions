# PR Analysis

## Why

### Reason for the change

Identify the problem, requirement, or objective motivating the PR. Cite the relevant issue, specification, request, or commit. For regressions, identify the trigger, known cause, and verified introducing commit, or record the earliest confirmed bad revision and what is unknown.

- <Reason and source>

### Reasons for implementation choices

Explain why specific implementation choices were made. Reference the corresponding How entries and the source of the rationale. Record material constraints or rejected alternatives when documented. Distinguish documented intent from inference; mark unknown reasons rather than inventing them.

- <How ID>: <Reason for choice; source>

## What

Inventory all changed code as bullets. Assign each entry a unique ID and identify the file or module, enclosing symbol where applicable, and exact changed line range(s) in the base and head revisions. Identify additions, removals, or modifications. Group contiguous changed lines within the same code element; account for every changed line, including deletions and changes to test code. Describe only what code was changed and where. Do not include functionality, motivation, testing results, validation, or meta disclosures.

- W1: <Path / symbol; base line range; head line range; code added, removed, or modified>
- W2: <...>

## How

Write one human-readable bullet for each What entry, using its ID. Explain how the functionality or structure of that code differs from the previous implementation. Do not merely restate the location or syntax. After completing all bullets, assign exactly one Core Change Identification (CCI) classification to each:

- **Core:** Directly implements the reason for the change.
- **Supporting:** Enables, integrates, adapts, or verifies a core change.
- **Incidental:** Does not materially contribute to the reason for the change.

Every What entry must have exactly one corresponding How entry. Do not omit incidental changes from the analysis.

- W1 [core | supporting | incidental]: <Technical change in functionality or structure>
- W2 [core | supporting | incidental]: <...>

## Impact

Determine the blast radius of the changes using What and How. Trace affected modules, callers, dependencies, interfaces, data flows, and behavior beyond the edited lines. Identify changed or preserved contracts when relevant. Reference the corresponding How IDs and state the concrete effect. Do not speculate about benefits or claim unverified effects as facts.

- <How ID(s)>: <Affected part of the codebase and concrete effect>

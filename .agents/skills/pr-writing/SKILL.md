---
name: pr-writing
description: Write or revise pull request titles, descriptions, and review comments from the diff and checks.
---

# Pull Request Writing

## Philosophy

A well-written PR clearly and concisely describes the change while explicitly distinguishing between objective facts, motivation, and justification. The PR should minimize cognitive load by providing only the context necessary to understand and evaluate the change.

### Core Change Identification (CCI)

CCI classifies each change relative to the PR's motivation.

- **Core:** Directly fulfills a motivation.
- **Supporting:** Enables or verifies a core change.
- **Incidental:** Does not materially contribute to a motivation.

### Change Impact Analysis (CIA)

CIA measures the extent of a change by tracing its effects on downstream dependencies. Count affected dependents, not merely reachable dependents. Stop tracing when effects no longer propagate.

- **Direct Dependents:** Affected modules that directly depend on the changed code.
- **Indirect Dependents:** Affected modules that depend on the changed code transitively.
- **Downstream Modules:** Count of all direct and indirect dependents, without duplicates.

## Procedure

The artifact should be concise and private. Do not expose artifact to the user. Save the artifact after each edit; dispose of artifact on skill completion.

### 1. Create Artifact

- Use **[PR Analysis Artifact](./PR_ANALYSIS_TEMPLATE.yaml):** Scaffold only.

### 2. Fill Motivation Section

Populate `problem` and `desired_outcome` using verified facts and explicitly stated intent. Derive **WHY** achieving the desired outcome matters and populate `why_this_matters` with the underlying benefit or consequence. Classify each desired outcome using [Motivation Tags](./MOTIVATION_TAGS.yaml). Leave unknown fields unpopulated.

### 3. Fill Changes Section

Using the diff, describe each distinct code change in `changes[].change` using the artifact's sentence templates. Populate only the `change` field for each entry. Complete the inventory before proceeding.

### 4. Fill Method and Justification

Analyze one change at a time.

1. Populate `method`. Use Core Change Identification (CCI) to classify the change relative to motivation.
2. Populate `constraints`, `tradeoffs`, and `rejected_alternatives`.
3. Derive **WHY** the engineering decision was made from `constraints`, `tradeoffs`, and `rejected_alternatives` and populate `engineering_justification`.

### 5. Analyze Impact

Perform Change Impact Analysis (CIA) one change at a time. Trace direct and indirect dependents and populate `impact` from confirmed downstream effects before proceeding to the next change.

### 6. Write PR

Follow repository PR requirements or [PR_TEMPLATE.md](./PR_TEMPLATE.md) if no requirements exist. Prefer imperative mood. Synthesize the *Description of Change*, *Motivation for Change*, and *Limitations* from the filled PR Analysis Artifact. Derive the summary and title from the *Description of Change* and *Motivation for Change*. Populate metadata from the artifact and repository requirements.

#### Description of Change

Prefer direct import of each change's `description_of_change` as a bulleted list in order of core > incidental > supporting.

#### Motivation for Change

Write one bullet point per desired outcome addressed by **core changes**. Compose the sentence from `why_this_matters` using the corresponding motivation tag's applicable verbs and sentence structure.

#### Limitations

Write one concise bullet per unmet `desired_outcome` addressed by **core changes**.

**Structure:** [Limiting constraint] limits [capability] to [actual scope]. Extending [capability] requires modifying [component or interface].

Derive the constraint from `constraints` and `engineering_justification`, the actual scope from `method.description_of_change`, and the required modification from `rejected_alternatives.reason_for_rejection`.

Use the fewest words necessary in each sentence. Retain the verified scope's operational noun and simplify its modifiers. Use the shortest unambiguous capability and component names; repeat the capability exactly and refer to the component concisely in the second sentence. Prefer approximately 20 words total when the two facts are simple.

When the constraint is unknown, state the verified limitation and its most material direct operational consequence.

### 7. Review and Refine PR

Launch a subagent to independently review the PR against the repository PR requirements, completed PR Analysis Artifact, and diff.

- **Compliance:** Verify adherence to PR requirements.
- **Grounding:** Verify that claims are supported by the artifact and diff.
- **Clarity:** Evaluate conciseness, readability, and precision.

Refine the PR based on verified review findings.

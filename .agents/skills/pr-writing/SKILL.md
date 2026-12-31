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
2. For each constraint, populate `constraint`, `tradeoffs`, and `rejected_alternatives`.
3. Derive `delta_outcome_vs_desired_outcome` by comparing the actual outcome in `method.description_of_change` with `desired_outcome` and identifying the shortfall attributable to the constraint.
4. Populate `classification` using [Constraint Types](./CONSTRAINT_TYPES.yaml).
5. For each unmet `desired_outcome`, populate `limitation` using the artifact's structure and corresponding constraint classification's word banks. Leave `limitation` unpopulated when information required by the structure is unknown and prompt the user for more information.

Use the fewest words necessary in each limitation sentence. Retain the verified scope's operational noun and simplify its modifiers. Use the shortest unambiguous capability and component names. Prefer approximately 20 words total when the two facts are simple.

### 5. Analyze Impact

1. Perform Change Impact Analysis (CIA) one change at a time. Trace direct and indirect dependents and populate `impact` from confirmed downstream effects.
2. Classify `severity` using the artifact thresholds.

### 6. Write PR

Follow repository PR requirements or [PR_TEMPLATE.md](./PR_TEMPLATE.md) if no requirements exist. Prefer imperative mood. Write the *Description of Change*, *Motivation for Change*, *Impact*, and *Limitations* from the filled PR Analysis Artifact. Derive the summary and title from the *Description of Change* and *Motivation for Change*. Populate metadata from the artifact and repository requirements.

#### Description of Change

Prefer direct import of each change's `description_of_change` as a bulleted list in order of core > incidental > supporting.

#### Motivation for Change

Write one bullet point per desired outcome addressed by **core changes**. Compose the sentence from `why_this_matters` using the corresponding motivation tag's applicable verbs and sentence structure.

#### Impact

- `None`: Omit.
- `Minor`: Minor — [downstream_modules_affected] downstream modules affected.
- `Major`: Major — [downstream_modules_affected] downstream modules affected. Perform [Change Impact Analysis](../change-impact-analysis/SKILL.md) and place a summary of the findings here.

#### Limitations

Directly import populated `limitation` statements for unmet `desired_outcome` addressed by **core changes** as a bulleted list.

### 7. Review and Refine PR

Launch a subagent to independently review the PR against the repository PR requirements, completed PR Analysis Artifact, and diff.

- **Compliance:** Verify adherence to PR requirements.
- **Grounding:** Verify that claims are supported by the artifact and diff.
- **Clarity:** Evaluate conciseness, readability, and precision.

Refine the PR based on verified review findings.

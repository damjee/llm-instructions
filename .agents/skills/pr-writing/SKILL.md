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
- **Downstream Modules:** Count of all direct and indirect dependants, without duplicates.

## Procedure

The artifact should be concise and private. Do not expose artifact to the user. Save the artifact after each edit; dispose of artifact on skill completion.

### 1. Create Artifact

- Use **[PR Analysis Artifact](./PR_ANALYSIS_TEMPLATE.yaml):** Scaffold only.

### 2. Fill Motivation Section

Populate each field of motivation using only verified facts and explicitly stated intent. Classify each desired outcome using [Motivation Tags](./MOTIVATION_TAGS.yaml). Do not speculate, infer motivation from the implementation, or include implementation justification. Leave unknown fields unpopulated.

See 

### 3. Fill Changes Section

Using the diff, describe each distinct code change in `changes[].change` using the artifact's sentence templates. Populate only the `change` field for each entry. Complete the inventory before proceeding.

### 4. Fill Method and Justification

Analyze one change at a time. Populate `method` and `justification` before proceeding to the next change. Use Core Change Identification (CCI) to classify each change relative to motivation.

### 5. Analyze Impact

Perform Change Impact Analysis (CIA) one change at a time. Trace direct and indirect dependents and populate `impact` from confirmed downstream effects before proceeding to the next change.

### 6. Write PR

Follow repository PR requirements or [PR_TEMPLATE.md](./PR_TEMPLATE.md) if no requirements exist. Synthesize the *Description of Change* and *Motivation for Change* from the filled PR Analysis Artifact. Derive the summary and title from the *Description of Change* and *Motivation for Change*. Populate metadata from the artifact and repository requirements.

#### Description of Change

Prefer past tense and direct import of each change's `description of change` as a bulleted list order of core > incidental > supporting.

#### Motivation for Change

Prefer bulleted list and writing one bullet point per desired outcome addressed by **core changes**. Use the diff to determine whether the desired outcome was achieved.
- **Achieved:** Derive **WHY** the desired outcome is important from `problem` and `desired_outcome`. Compose the sentence using the corresponding motivation tag's applicable verbs and `achieved` sentence structure.
- **Not achieved:** Derive the actual outcome from the diff and limiting constraints from the corresponding `justification`. Compose the sentence using the corresponding motivation tag's applicable verbs and `not_achieved` sentence structure.

### 7. Refine PR

Refine each PR section independently using CoD. Use the PR Analysis Artifact as the source and the section being refined as the target.

#### Chain of Density (CoD)

1. Identify 1–3 salient facts from the source material that are absent from the target text.
2. Rewrite the target text to incorporate those facts without increasing its length.
3. Preserve existing material facts through compression, abstraction, and consolidation.
4. Repeat until no additional salient facts can be incorporated without sacrificing accuracy, clarity, or readability.

Determine the salience of facts based on the purpose of the target text, not the source material alone.

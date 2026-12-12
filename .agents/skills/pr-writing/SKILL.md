---
name: pr-writing
description: Write or revise pull request titles, descriptions, and review comments from the diff and checks.
---

# Pull Request Writing

## Philosophy

A well-written PR clearly and concisely describes the change while explicitly distinguishing between objective facts, motivation, and justification. The PR should minimize cognitive load by providing only the context necessary to understand and evaluate the change.

## Procedure

The artifact should be concise and private. Do not expose artifact to the user. Save the artifact after each edit; dispose of artifact on skill completion.

### 1. Create Artifact

- Use **[PR Analysis Artifact](./PR_ANALYSIS_TEMPLATE.yaml):** Scaffold only.

### 2. Fill Motivation Section

Populate each field of `motivation` using only verified facts and explicitly stated intent. Do not speculate, infer motivation from the implementation, or include implementation justification. Leave unknown fields unpopulated.

### 3. Populate Changes

Perform each pass independently across all applicable entries.

1. **What/Where:** Inventory distinct code changes.
2. **How:** Describe functional changes.
3. **CCI:** Classify changes relative to motivation.
4. **Why:** Establish implementation justification.
5. **CIA:** Determine downstream impact.

### 4. Write PR

Follow repository PR requirements or [PR_TEMPLATE.md](./PR_TEMPLATE.md). Synthesize the description and reason for change before deriving the summary, title, and metadata.

### 5. Refine PR

Apply Chain of Density while preserving factual accuracy and readability.

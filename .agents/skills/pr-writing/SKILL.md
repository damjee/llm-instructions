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

- **[PR Analysis Artifact](./PR_ANALYSIS_TEMPLATE.yaml):** Datasheet for documenting PR information.

### 2. Populate Artifact

Perform each pass independently across all applicable entries.

1. **Motivation:** Identify the problems, desired outcomes, and origins.
2. **What/Where:** Inventory distinct code changes.
3. **How:** Describe functional changes.
4. **CCI:** Classify changes relative to motivation.
5. **Why:** Establish implementation justification.
6. **CIA:** Determine downstream impact.

### 3. Write PR

Follow repository PR requirements or [PR_TEMPLATE.md](./PR_TEMPLATE.md). Synthesize the description and reason for change before deriving the summary, title, and metadata.

### 4. Refine PR

Apply Chain of Density while preserving factual accuracy and readability.

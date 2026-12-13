---
name: pr-writing
description: Write or revise pull request titles, descriptions, and review comments from the diff and checks.
---

# Pull Request Writing

## Philosophy

A well-written PR clearly and concisely describes the change while explicitly distinguishing between objective facts, motivation, and justification. The PR should minimize cognitive load by providing only the context necessary to understand and evaluate the change.

### Core Change Identification (CCI)

Core Change Identification (CCI) is the process of classifying each change relative to its impact on the primary functionality of the system. Changes are categorized as:

- **Core:** Directly affect the primary functionality of the system.
- **Supporting:** Support core functionality but are not critical.
- **Incidental:** Peripheral changes that do not impact core functionality.

### Change Impact Analysis (CIA)

CIA analyzes the impact of a change by tracing its effects on dependencies and downstream modules. Perform CIA by tracing direct and indirect dependents and counting the quantity of affected modules.

- **Direct Dependents:** Modules that directly rely on the changed code.
- **Indirect Dependents:** Modules that rely on the changed code through other modules.
- **Downstream Modules:** Modules that consume or call the changed code, either directly or indirectly.

### Chain of Density

Chain of Density is the practice of ensuring that each change is described with sufficient context and rationale, linking motivation, method, justification, and impact. It helps maintain a coherent narrative across the PR, making it easier for reviewers to understand the reasoning behind each change.

## Procedure

The artifact should be concise and private. Do not expose artifact to the user. Save the artifact after each edit; dispose of artifact on skill completion.

### 1. Create Artifact

- Use **[PR Analysis Artifact](./PR_ANALYSIS_TEMPLATE.yaml):** Scaffold only.

### 2. Fill Motivation Section

Populate each field of `motivation` using only verified facts and explicitly stated intent. Do not speculate, infer motivation from the implementation, or include implementation justification. Leave unknown fields unpopulated.

### 3. Fill Changes Section

Using the diff, describe each distinct code change in `changes[].change` using the artifact's sentence templates. Populate only the `change` field for each entry. Complete the inventory before proceeding.

### 4. Fill Method and Justification

Analyze one change at a time. Populate `method` and `justification` before proceeding to the next change. Use Core Change Identification (CCI) to classify each change relative to motivation.

### 5. Analyze Impact

Perform Change Impact Analysis (CIA) one change at a time. Trace direct and indirect dependents and populate `impact` from confirmed downstream effects before proceeding to the next change.

### 6. Write PR

Follow repository PR requirements or [PR_TEMPLATE.md](./PR_TEMPLATE.md). Synthesize the description and reason for change before deriving the summary, title, and metadata.

### 7. Refine PR

Apply Chain of Density while preserving factual accuracy and readability.

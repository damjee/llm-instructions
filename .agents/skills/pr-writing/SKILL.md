---
name: pr-writing
description: Write or revise pull request titles, descriptions, and review comments from the diff and checks.
---

# Pull Request Writing

## Philosophy

A well-written PR clearly and concisely describes the change while explicitly distinguishing between objective facts, motivation, and justification. The PR should minimize cognitive load by providing only the context necessary to understand and evaluate the change.

## Requirements

- Apply the content guidance even when the repository uses different headings.
- Read the diff against its intended base, linked issues, and relevant check results. Inspect history for regressions.
- Replace placeholders and omit empty optional fields.
- Include evidence or caveats only when they inform a concrete review decision or the repository requires them. Omit routine passing checks and generic verification or rollback sections. Check boxes only with evidence.
- In the final PR, do not repeat information across sections or enumerate individual edits. Do not invent intent.

## Procedure

For PR descriptions, create a working copy of [PR_ANALYSIS_TEMPLATE.yaml](./PR_ANALYSIS_TEMPLATE.yaml). Follow its field instructions and preserve its structure. Read the diff against its intended base, linked issues, requirements, commit history, relevant checks, and repository metadata. Complete and save each analysis pass before starting the next.

### Analysis

1. **Why (motivation):** Fill `motivation` with the problems or requirements, desired outcomes, and their origins.
2. **What and Where:** Populate `changes[].change` for the entire diff. Identify what code changed and where, without describing how it works, why it changed, or testing and validation. Summarize the diff rather than reproduce it.
3. **How:** Iterate through the changes and fill every `method.description_of_change` with the functional difference from the previous implementation.
4. **Core Change Identification (CCI):** After completing all descriptions, classify each change in `method.classification` as core (directly implements a motivation), supporting (enables or verifies a core change), or incidental (does not materially contribute to a motivation).
5. **Why (justification):** Iterate through every change in inventory order and fill its `justification`. Explain why the implementation described in How was chosen, including known constraints, tradeoffs, and rejected alternatives. Do not invent rationale.
6. **Impact — Change Impact Analysis (CIA):** For each change, trace direct and transitive dependents in the base and head. Determine which dependents are affected and stop tracing where the effect no longer propagates. Deduplicate affected dependents within the change; count direct and indirect dependents separately and list affected downstream modules in `impact`. Do not count mere dependency reachability as impact, duplicate diff metrics, or assign severity. Record unknown measurements as null.

### PR writing

7. Write Description of Change and Reason for Change from the completed artifact. Use core changes to establish the description; include supporting changes and impact when material to review. Exclude incidental details unless relevant to a review decision. Synthesize overall impact qualitatively; do not sum overlapping per-change counts.
8. Derive Summary from the description and reason, then write the title and metadata.
9. Apply Chain of Density to the final PR: identify missing material facts, replace vague or redundant wording with those facts without increasing length, and repeat while clarity improves. Preserve specific technical facts and necessary context; do not compress at the expense of accuracy or readability. Use the required repository layout or the default PR template.

Keep the analysis as a separate working artifact; do not include it in the PR or commit it with the code.

## Contents

- **Title:** Name the main change in a short imperative phrase at the affected layer.
- **Topic:** Name the subsystem or kind of work in a few domain words. Use an existing label or repository prefix when useful; avoid redundant classification.
- **Summary:** In one or two sentences, lead with the affected component and what the PR adds, fixes, or changes. Then state why it matters. Make the nature of the change explicit rather than leaving it to the title or the user benefit.
  - **New feature:** Name the capability added to the component and the need it meets.
  - **Bug fix:** State the failure trigger, known cause, and fix. For a regression, link the verified introducing commit. If it cannot be verified, give the earliest confirmed bad revision or known trigger and state what is unknown.
  - **Other change:** Name the affected component and what changes in it. State whether external behavior is unchanged when that distinction matters.
- **Description of Change:** Lead with the changed rule, interface, mechanism, or data flow. Describe what changed, how it works, when it applies, and where it takes effect, as relevant. Use a brief before/after contrast only when it clarifies the implementation. Do not lead with historical behavior or list files in place of describing the change. Reserve reasons and approach judgments for Motivation.
- **Reason for Change:** Say why the work is needed: fix a bug, meet a requirement, or achieve a stated objective. If the choice of approach matters, explain the tradeoff using evidence. Don't repeat the summary or invent intent.
  - Omit the Motivation section if it adds no context beyond the Summary, unless the repository requires it.

## Metadata

- **Labels:** Use existing repository labels for the change type or affected area. Don't add redundant labels or invent new ones.
- **Milestone:** Use the designated milestone only when the work has a known delivery target.
- **Tags and prefixes:** Follow repository conventions for PR classifications. Git release tags do not classify PRs. Don't create labels, milestones, or tags without authorization.
- **Linked issues:** Link the issues this change addresses. Use a closing keyword only for full resolution. Keep links on the metadata line or in the summary unless the repository requires a separate section.

## Review comments

When asked for review feedback, write `label (decoration): subject`. The subject states the finding, not just the topic. Add only what the label requires; give the code location unless the comment is already inline.

**Labels**

- `issue`: Expected behavior or constraint, actual behavior, and consequence.
- `suggestion`: Proposed improvement and why it is better.
- `question`: What is uncertain and what would resolve it.
- `nitpick`: A minor preference and the requested edit.
- `todo`: A small necessary change and what must be done.
- `praise`: The specific choice that works well and why.
- `note`: Relevant information that needs no action.

**Decorations**

- `blocking`: Must be resolved before merge.
- `non-blocking`: Does not have to be resolved before merge.
- `if-minor`: Worth doing only if the fix is small. Use only where the repository uses it.

Certainty is separate from severity: an unverified concern is a question, not an established issue.

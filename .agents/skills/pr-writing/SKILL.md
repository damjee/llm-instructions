---
name: pr-writing
description: Write or revise pull request titles, descriptions, and review comments from the diff and checks.
---

# Pull Request Writing

## Overview

Use repository specific guidelines, layouts, and requirements when they exist. Write PRs with concise high impact word choice. Use the template [PR_TEMPLATE.md](./PR_TEMPLATE.md) when no other standards exist. When standards are vague default to a layout as close as possible to the template. Ensure that the PR has a clear title, summary, description of change, and reason for change documentation. Use domain tags, descriptions, and domain language to increase clarity without adding excessive verbiage.

## PR requirements

- Apply the content guidance even when the repository uses different headings.
- Read the diff against its intended base, linked issues, and relevant check results. Inspect history for regressions.
- Replace placeholders and omit empty optional fields.
- Include evidence or caveats only when they inform a concrete review decision or the repository requires them. Omit routine passing checks and generic verification or rollback sections. Check boxes only with evidence.
- Do not repeat information across sections, enumerate individual edits, or invent intent.

## Contents

- **Title:** Name the main change in a short imperative phrase at the affected layer.
- **Topic:** Name the subsystem or kind of work in a few domain words. Use an existing label or repository prefix when useful; avoid redundant classification.
- **Summary:** In one or two sentences, lead with the affected component and what the PR adds, fixes, or changes. Then state why it matters. Make the nature of the change explicit rather than leaving it to the title or the user benefit.
  - **New feature:** Name the capability added to the component and the need it meets.
  - **Bug fix:** State the failure trigger, known cause, and fix. For a regression, link the verified introducing commit. If it cannot be verified, give the earliest confirmed bad revision or known trigger and state what is unknown.
  - **Other change:** Name the affected component and what changes in it. State whether external behavior is unchanged when that distinction matters.
- **Description of Change:** Lead with the changed rule, interface, mechanism, or data flow. Describe what changed, how it works, when it applies, and where it takes effect, as relevant. Use a brief before/after contrast only when it clarifies the implementation. Do not lead with historical behavior or list files in place of describing the change. Reserve reasons and approach judgments for Motivation.
- **Motivation (optional):** Include only when the actual reason for the change or the choice of approach adds material context beyond the Summary. Omit the section otherwise, unless the repository requires it. Do not repeat the failure narrative or implementation, or invent benefits or intent.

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

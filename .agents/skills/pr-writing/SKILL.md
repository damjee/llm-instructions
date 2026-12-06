---
name: pr-writing
description: Write or revise pull request titles, descriptions, and review comments from the diff and checks.
---

# Pull Request Writing

## Overview

Follow repository PR requirements. Use [PR_TEMPLATE.md](./PR_TEMPLATE.md) where the repository leaves the layout open. Write a concise title, summary, description of change, and reason for change. Use the repository's domain terms and metadata to classify the work.

## Method

1. Read the diff against its intended base, the linked issues, and the check results. Inspect history for bug fixes.
2. Use the repository's required layout first; use the sidecar for unspecified sections. Replace placeholders and omit empty optional fields. Use the guidance under Contents even when the repository uses different headings.
3. Put proof where it supports a claim. For material checks, state what passed, failed, is pending, or was not run, and what it covers. Add a separate section only if the reviewer needs a distinct action or the repository requires it. Check boxes only with evidence.

## Contents

- **Title:** Name the main change in a short imperative phrase at the affected layer: “Prevent duplicate import emails,” not “Update import logic.”
- **Topic:** Name the subsystem or kind of work in a few domain words. Use a repository prefix or one metadata line only when it adds information.
- **Summary:** In one or two sentences, explain what the PR changes and why it matters. Give enough context to understand the change without reading the diff. Leave implementation detail and approach tradeoffs to the later sections.
  - **New feature:** Say who can do what now and what need it meets.
  - **Bug fix:** Say when or where it fails, what causes it if known, and how the change fixes it. For a regression, link the verified introducing commit. If unknown, give the earliest confirmed bad revision or known trigger and say what is unverified.
  - **Other change:** Name the affected component or workflow, what changes for it, and the objective. Say if external behavior stays the same when that distinction matters.
- **Description of Change:** State facts a reviewer can verify in the diff, checks, or observed behavior. Cover the relevant details:
  - **What:** Name the behavior, interface, or state that changed. Give before and after when behavior changes.
  - **How:** Name the rule, mechanism, or data flow the change uses.
  - **When:** State the trigger, condition, or point in the workflow where it applies.
  - **Where:** Name the affected component, layer, or surface. Don't list files as a substitute.
  - Put **why**, opinions, and judgments about the approach in **Motivation**, not here.
- **Reason for Change:** Say why the work is needed: fix a bug, meet a requirement, or achieve a stated objective. If the choice of approach matters, explain the tradeoff using evidence. Don't repeat the summary or invent intent.

## Metadata

- **Labels:** Use existing repository labels for the change type or affected area. Don't add redundant labels or invent new ones.
- **Milestone:** Use the designated milestone only when the work has a known delivery target.
- **Tags and prefixes:** Follow repository conventions for PR classifications. Git release tags do not classify PRs. Don't create labels, milestones, or tags without authorization.
- **Linked issues:** Link the issues this change addresses. Use a closing keyword only for full resolution. Keep links on the metadata line or in the summary unless the repository requires a separate section.

## Review comments

When asked for review feedback, write `label (decoration): subject`. The subject states the finding, not just the topic. Add only what the label requires; give the code location unless the comment is already inline.

| Label or decoration | What to include or what it means |
| --- | --- |
| `issue` | Expected behavior or constraint, actual behavior, and consequence. |
| `suggestion` | Proposed improvement and why it is better. |
| `question` | What is uncertain and what would resolve it. |
| `nitpick` | A minor preference and the requested edit. |
| `todo` | A small necessary change and what must be done. |
| `praise` | The specific choice that works well and why. |
| `note` | Relevant information that needs no action. |
| `blocking` (decoration) | Must be resolved before merge. |
| `non-blocking` (decoration) | Does not have to be resolved before merge. |

Use `if-minor` for a request worth doing only if the fix is small, and only where the repository uses it. Certainty is separate from severity: an unverified concern is a question, not an established issue.

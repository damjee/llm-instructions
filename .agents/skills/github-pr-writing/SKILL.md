---
name: github-pr-writing
description: Apply GitHub-specific pull request conventions for labels, issue-closing keywords, issue and PR references, and repository-approved syntax. Use when drafting, revising, creating, or updating GitHub pull requests, independently or alongside another PR-writing skill.
---

# GitHub PR Writing

Apply this skill as a GitHub-specific layer. Preserve the companion PR-writing skill's structure, content, and tone. When working independently, use a concise summary of the change. Defer to explicit repository standards for labels, reference syntax, and placement. Check the repository's contribution guidance, PR template, and existing labels; consult established PRs when conventions are unclear.

## Labels

Apply relevant existing GitHub labels to the PR. Prefer repository-defined labels and follow their established meanings. If drafting without publishing, identify applicable labels separately from the PR body.

Use this default-label bank when repository-specific guidance is absent and the labels already exist:

| Label | Use |
| --- | --- |
| accessibility | Accessibility improvements or barriers |
| bug | Incorrect or unexpected behavior |
| documentation | Documentation changes |
| duplicate | Work already tracked elsewhere |
| enhancement | New or improved functionality |
| good first issue | Work suitable for first-time contributors |
| help wanted | Assistance requested |
| invalid | Invalid or irrelevant work |
| question | Clarification required |
| wontfix | Work not being pursued |

Apply only labels that accurately describe the PR. Verify that each label exists in the target repository. Never create, rename, or invent labels; omit a label if no suitable existing label is available.

## Issue and PR references

Place the primary verified issue or PR reference on the first independent line of the PR summary, followed by a blank line and the change summary. Place additional verified references on their own lines in the same reference block. Preserve any summary heading required by the companion skill or repository template.

Use a native closing keyword only for an issue fully completed by the PR. Prefer `Closes`, `Fixes`, or `Resolves`; the native alternatives `Close`, `Closed`, `Fix`, `Fixed`, `Resolve`, and `Resolved` are also valid. GitHub closes linked issues when the PR is merged into the default branch. Use a non-closing reference for partial work, related PRs, or context.

Use `#284` for a reference in the same repository and `owner/repo#284` for a cross-repository reference. Write reference lines as plain text, not inline code, bullets, or prose fragments. Never invent an ID. If no relevant reference can be verified, omit the reference block.

Example:

```markdown
Fix #284

Implements the case check on the user's API.
```

## Approved reference and custom syntax

Use the repository's documented syntax when available. Otherwise, use the following approved non-closing reference conventions:

| Syntax | Meaning |
| --- | --- |
| `Refs #284` | References work or contributes without completing it |
| `Related to #284` | Provides relevant context |
| `Implements #284` | Implements work associated with an issue without requesting closure |
| `Depends on #285` | Identifies a dependency |
| `Follow-up to #286` | Identifies earlier work continued by this PR |

These are textual conventions, not native GitHub automation keywords; the issue or PR number creates the cross-reference. Do not assume that they change status or enforce dependencies. Use repository-specific custom keywords or commands only when their supported syntax and behavior are documented or otherwise verified. Do not invent custom commands or trigger automation implicitly.

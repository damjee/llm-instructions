---
name: pr-writing
description: Write or revise pull request titles and descriptions from the diff and checks.
---

# Pull Request Writing

Follow the repository’s PR submission guidelines and template when they differ from this skill. Otherwise, use the default template below. Read the diff against its intended base, linked work, and check results. Replace the placeholders and omit the optional line if it adds nothing.

## Default template

```markdown
Title: <Specific change at the affected layer>

<Optional: topic · related issue · relevant repository metadata>

## Summary

<When or where the problem appears, its verified cause, and how this PR addresses it. For a bug, inspect history and link the verified introducing commit. If it is unknown, say so and give the earliest confirmed failure or known trigger.>

## Description of Change

<What changed in the code: the component and exact rule, data flow, or before/after behavior. Skip file inventories.>

## Motivation

<Why make the change. If the choice of approach matters, name the supported tradeoff. Don’t repeat the problem or the implementation.>
```

Include evidence or a safeguard only if it helps review. Say what a check verified or what a step protects, with material limits. Add a separate section only if required or if the reviewer has a distinct action.

Use existing labels, tags, and milestones only when applicable. Close an issue only if the PR resolves it. Check required boxes only with evidence.

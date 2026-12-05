---
name: pr-writing
description: Draft or revise a pull request title and description from the actual change and verification evidence, so reviewers know what to review.
---

# Pull Request Writing

## Philosophy

A pull request description is a briefing for the reviewer, not a transcript of the diff.

## Procedure

1. Read the diff against its intended base, any linked issue, and the repository's pull request template. Title the PR with the main change. Open with what changed and why it matters.
2. Summarize meaningful behavior or contract changes. Call out review-sensitive decisions, risks, and rollout or compatibility concerns only when they apply. Point to a specific area when it needs particular attention.
3. Report verification actually performed and its result. Distinguish passing, failing, and unrun checks; do not imply coverage beyond the evidence. Include an exact command or reproduction when it helps a reviewer repeat a non-obvious check.
4. Link related issues; use closing keywords only when this change resolves the full issue.

Omit file-by-file narration, work logs, and sections with nothing to say unless the template requires them. Make remaining decisions or gaps clear.

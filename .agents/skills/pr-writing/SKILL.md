---
name: pr-writing
description: Draft or revise a pull request title and description from the actual change and verification evidence so reviewers know what to inspect.
---

# Pull Request Writing

## Philosophy

Show reviewers where to focus and what the evidence supports.

## Method

1. Follow the repository PR template. Read the diff against the intended base for actual changes, the linked request for intent (if available), and the verification results. Title the PR with the main change at the layer it affects; lead with what changed and why. For behavior changes, describe before and after.
2. Explain consequential decisions or risks (e.g., contracts, compatibility, rollout). Attach each constraint to the action it governs. Point reviewers to the area or decision worth a closer look. Flag unfinished scope that affects review.
3. Report actual verification on this change. Name relevant checks and their status: passed, failed, pending, or not run. Give a command or reproduction when it helps repeat the check. Do not extrapolate coverage.
4. Link relevant issues; use closing keywords only for full resolution. Drop empty optional sections and file-by-file narration. Keep required fields; check off work or verification only with evidence.

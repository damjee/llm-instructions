---
name: pr-writing
description: Draft or revise a pull request title and description from the actual change and verification evidence so reviewers know what to inspect.
---

# Pull Request Writing

## Philosophy

A pull request description helps reviewers decide what needs attention and how much confidence the evidence supports.

## Method

1. Read the diff against the intended base, the linked request if available, the verification results, and the repository's pull request template. Use the request for intent and the diff for what this patch actually changes. Title the PR with its main change; open with what changed and why. If behavior changed, describe the before and after.
2. Explain the consequential decisions or risks, such as a contract change, compatibility concern, or rollout dependency. Point reviewers to the area or choice that merits a closer look. Name unfinished scope when it affects review; a partial fix is not the whole requested outcome.
3. Match verification claims to what was actually run on the change. Distinguish checks that passed or failed from checks that are pending or not run. Name the relevant check and result; give a command or reproduction when it helps reviewers repeat it. Do not infer broader coverage from a narrow check.
4. Link relevant issues; use closing keywords only when the patch fully resolves the issue. Drop empty optional sections and file-by-file narration. Keep required template fields, but do not check off work or verification without evidence.

---
name: pr-writing
description: Write or revise pull request titles and descriptions from the diff and checks.
---

# Pull Request Writing

## Overview

Use repository specific guidelines, layouts, and requirements when they exist. Write PRs with concise high impact word choice. Use the template [PR_TEMPLATE.md](./PR_TEMPLATE.md) when no other standards exist. When standards are vague default to a layout as close as possible to the template. Ensure that the PR has a clear title, summary, description of change, and reason for change documentation. Use domain tags, descriptions, and domain language to increase clarity without adding excessive verbiage.

## Method

1. Read the diff against its intended base; review linked requests and check results. Title the main change at the affected layer. Put useful metadata or context on one plain line above the sections. No parenthetical disclaimers.
2. Follow the repository’s PR submission guidelines and template when they differ. Otherwise, read and use . Replace its placeholders and omit empty optional fields. Keep these purposes distinct:
   - **Summary:** State the problem or unmet need, with its origin or trigger and concrete cause where known, then explain how the change addresses it at a high level. For bug fixes, inspect revision history and link the verified introducing commit. If introduction is unverified, say so and give the earliest confirmed bad revision or known trigger.
   - **Description:** Name the component and exact rule, data flow, or behavior changed. For behavior, give before/after; skip broad outcomes and file lists.
   - **Motivation:** State the consequence prevented or requirement met. Explain the choice of approach when material and supported. Keep routine fixes brief; don't repeat the problem or change, or guess intent.
3. Put only decision-relevant proof or safeguards in the section they support. No stock Verification or Deploy sections. Add one only for a distinct material reviewer action, check, or template requirement. For material checks, give status (passed, failed, pending, not run), coverage, and limits; give a reproduction if useful. Name each safeguard’s step and protected outcome. Flag review-relevant risks and unfinished scope.
4. Explain issue links; use closing keywords only for full resolution. Suggest only applicable existing labels, tags, or milestones; milestones require a known delivery target. Keep required fields; check boxes only with evidence. Cut repetition and empty optional sections.

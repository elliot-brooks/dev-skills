---
name: draft-pr
description: Draft or revise a clear PR title and high-level description using the repository’s template.
---

Read the diff against the PR base. Let the repository’s current guidance and template define the structure, headings and order. If there’s no template, choose the simplest layout that fits the change.

Write in plain British English. Keep the title short and clear. Use Conventional Commits and an imperative verb unless the repository specifies otherwise.

Lead with the problem and its consequence. Keep the description high-level. Omit minor edits and implementation details unless they help reviewers understand the main change, its impact or a risk.

Use concise, action-led bullets for changes and impact. Group related edits into one point per meaningful change.

- Describe what changed with verbs such as Added, Replaced or Removed. Include important test cases added or changed and what they check.
- Explain the impact through observable differences. What can users do now? How do components interact differently? Use a diagram when it makes the change easier to follow.
- Mention a filename only when it helps reviewers locate a key change. Use inline code without hyperlinks.

Avoid repeating points across sections. Distinguish tests added from results verified.

Return the title and description as copyable Markdown. Publish only on request.

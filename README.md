# Developer Agent Skills

A portable collection of developer-focused skills for multiple agents that support the [Agent Skills specification](https://agentskills.io/specification).

## Available skills

| Skill                                                      | Purpose                                                                               |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [`plan`](skills/plan/SKILL.md)                             | Inspect a codebase and produce an implementation-ready Markdown plan.                 |
| [`visual-plan`](skills/visual-plan/SKILL.md)               | Create a free-form HTML implementation diagram with interactive pan and zoom.         |
| [`visualize`](skills/visualize/SKILL.md)                   | Turn systems, flows, hierarchies, and concepts into interactive visual explanations.  |
| [`scrutinize`](skills/scrutinize/SKILL.md)                 | Stress-test a technical plan, surface hidden assumptions, and recommend improvements. |
| [`assist-code-review`](skills/assist-code-review/SKILL.md) | Help build a mental model of a code change to aid in reviewing it.                    |
| [`draft-pr`](skills/draft-pr/SKILL.md)                     | Draft a concise PR title and description using the repository’s template.             |

## Install

```bash
npx skills add elliot-brooks/dev-skills
```

## Useful Resources

- [Agent Skills specification](https://agentskills.io/specification)
- [`skills` CLI documentation](https://github.com/vercel-labs/skills)
- [skills.sh](https://skills.sh)

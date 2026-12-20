# intentional-ui

`intentional-ui` is an Agent Skill for designing, editing, and reviewing interfaces. It helps an agent decide whether a pattern serves a user task, explain where it causes friction, and verify the result. It works with the project's existing framework and design system. Its visual guidance also applies to standalone graphics such as illustrations and social posts.

The [skill entrypoint](intentional-ui/SKILL.md) covers when to understand, design, review, and verify. Seven focused references cover practical patterns, task flow and content, visual hierarchy, interaction states, accessibility and input, review, and previews. The references contain sourced HCI guidance agents can use offline.

## Install

Copy the complete [`intentional-ui/` folder](intentional-ui/) into the destination in your project. When updating, replace the installed folder as a unit so the entrypoint and its references stay together.

| Host | Skill file in the project | Explicit invocation |
| --- | --- | --- |
| Claude Code | `.claude/skills/intentional-ui/SKILL.md` | `/intentional-ui` |
| Codex CLI or IDE | `.agents/skills/intentional-ui/SKILL.md` | `$intentional-ui` |

Use the explicit invocation with your request when you want to choose the skill yourself. Automatic selection depends on the host and settings. [Claude Code skills](https://code.claude.com/docs/en/skills), [Codex skills](https://learn.chatgpt.com/docs/build-skills), [Agent Skills specification](https://agentskills.io/specification).

## Example requests

- “Design a mobile appointment rescheduling flow. Keep the existing booking until the change is confirmed.”
- “Rename the Owner column to Assignee and keep the labeled status indicators.”
- “Review this settings screen for someone trying to recover their account.”
- “Show two ways to recover focus after this form fails. Let me try each with the keyboard before choosing.”
- “Review this social graphic at feed size for reading order and legibility.”

The agent can start with the requested work. A design review returns prioritized findings and the evidence behind them. A temporary comparison is useful when seeing or trying the alternatives could change the decision.

## Releases

Download `intentional-ui.zip` from [GitHub Releases](https://github.com/kriss-u/intentional-ui/releases), extract it, and install the included skill folder.

The [release workflow](.github/workflows/release.yml) runs on pushes to `main` that change `intentional-ui/**`. It calculates the next version and release notes from Conventional Commits that touched that folder. Use `feat(intentional-ui): ...` for a new capability, `fix(intentional-ui): ...` for a correction, and `!` or a `BREAKING CHANGE` footer for an incompatible change. The workflow starts at `v0.1.0` and skips publication when there are no unreleased features, fixes, performance changes, or breaking changes to the skill. [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), [git-cliff versioning](https://git-cliff.org/docs/usage/bump-version/).

## License

[MIT](LICENSE)

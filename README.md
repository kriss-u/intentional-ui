# intentional-ui

`intentional-ui` is an Agent Skill for designing, editing, and reviewing interfaces. It helps an agent decide whether a pattern serves a user task, explain where it causes friction, and verify the result. It works with the project's existing framework and design system. Its visual guidance also applies to standalone graphics such as illustrations and social posts.

The [skill entrypoint](skills/intentional-ui/SKILL.md) covers when to understand, design, review, and verify. Seven focused references cover practical patterns, task flow and content, visual hierarchy, interaction states, accessibility and input, review, and previews. The references contain sourced HCI guidance agents can use offline.

## Install

This repository is the skill and an installable plugin for each host. Every host reads the same [`skills/intentional-ui/`](skills/intentional-ui/) folder, so all of them get the same revision.

| Host | Install | Update | Invocation |
| --- | --- | --- | --- |
| Claude Code | `/plugin install intentional-ui --marketplace kriss-u/intentional-ui` | Turn on auto-update in `/plugin` → Marketplaces, or run `claude plugin update intentional-ui@intentional-ui` | `/intentional-ui:intentional-ui` |
| Codex CLI, IDE, and ChatGPT desktop | `codex plugin marketplace add kriss-u/intentional-ui`, then `codex plugin add intentional-ui@intentional-ui` | `codex plugin marketplace upgrade intentional-ui` | `$intentional-ui` |
| Gemini CLI | `gemini extensions install https://github.com/kriss-u/intentional-ui --auto-update` | Automatic with `--auto-update`, or `gemini extensions update intentional-ui` | Selected automatically |
| Antigravity | `agy plugin install https://github.com/kriss-u/intentional-ui` | Reinstall from the same URL | `/intentional-ui` |
| Cursor | Install the plugin from the Cursor marketplace, or copy the skill folder into `~/.cursor/skills/` | Marketplace updates, or replace the folder | `/intentional-ui` |
| Claude apps | Download `intentional-ui.zip` from [Releases](https://github.com/kriss-u/intentional-ui/releases) and upload it under Settings → Capabilities → Skills | Upload the newer zip | Selected automatically |

Each host reads its own manifest. All of them point at the same skill folder.

| File | Host |
| --- | --- |
| [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json), [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) | Claude Code |
| [`plugin.json`](plugin.json), [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json), [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json) | Codex and ChatGPT ([Agent Plugins](https://agent-plugins.org) format, with the Codex fallback) |
| [`gemini-extension.json`](gemini-extension.json) | Gemini CLI |
| [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) | Cursor |

Claude Code does not auto-update third-party marketplaces by default. Turn it on for this marketplace once and new releases arrive at startup.

### Manual install

For any other agent that supports [Agent Skills](https://agentskills.io/specification), copy the whole `skills/intentional-ui/` folder into that agent's skills directory. When updating, replace the folder as a unit so the entrypoint and its references stay together.

| Host | Project skills directory | User skills directory |
| --- | --- | --- |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` |
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |

To work on the skill and use your edits right away, symlink the folder instead of copying it, for example `ln -s "$PWD/skills/intentional-ui" ~/.claude/skills/intentional-ui`.

Use the explicit invocation with your request when you want to choose the skill yourself. Automatic selection depends on the host and settings. [Claude Code plugins](https://code.claude.com/docs/en/plugins/install), [Codex plugins](https://developers.openai.com/plugins/build/plugins), [Gemini CLI extensions](https://geminicli.com/docs/extensions/reference/), [Antigravity skills](https://antigravity.google/docs/skills), [Cursor plugins](https://github.com/cursor/plugins).

## Example requests

- “Design a mobile appointment rescheduling flow. Keep the existing booking until the change is confirmed.”
- “Rename the Owner column to Assignee and keep the labeled status indicators.”
- “Review this settings screen for someone trying to recover their account.”
- “Show two ways to recover focus after this form fails. Let me try each with the keyboard before choosing.”
- “Review this social graphic at feed size for reading order and legibility.”

The agent can start with the requested work. A design review returns prioritized findings and the evidence behind them. A temporary comparison is useful when seeing or trying the alternatives could change the decision.

## Releases

Download `intentional-ui.zip` from [GitHub Releases](https://github.com/kriss-u/intentional-ui/releases). It holds the `intentional-ui/` skill folder.

The [release workflow](.github/workflows/release.yml) runs on pushes to `main` that change `skills/intentional-ui/**`. It calculates the next version and release notes from Conventional Commits that touched that folder. Use `feat(intentional-ui): ...` for a new capability, `fix(intentional-ui): ...` for a correction, and `!` or a `BREAKING CHANGE` footer for an incompatible change. Before tagging, it writes the new version into every plugin manifest and commits that change to `main`, so plugin hosts see the update. The workflow starts at `v0.1.0` and skips publication when there are no unreleased features, fixes, performance changes, or breaking changes to the skill. [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), [git-cliff versioning](https://git-cliff.org/docs/usage/bump-version/).

## License

[MIT](LICENSE)

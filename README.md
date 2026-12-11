# skills

Agent skills I use with Claude Code, Codex and T3 Code.

| Skill | What it does |
| --- | --- |
| [`coordinate-prs`](skills/coordinate-prs/SKILL.md) | Run a multi-PR project from one thread, with one delegated agent per PR |
| [`council`](skills/council/SKILL.md) | Get review or feedback from several models from different providers |
| [`finish-pr`](skills/finish-pr/SKILL.md) | Review rounds, fixes, CI and the PR description before a PR is reported done |
| [`plan-doc`](skills/plan-doc/SKILL.md) | Format for planning and design docs |
| [`ui-loop`](skills/ui-loop/SKILL.md) | Improve a UI's design quality round by round, scored by the council |

`coordinate-prs`, `council` and `ui-loop` use T3 Code's orchestration tools; `council` falls back to the harness's own subagents elsewhere. `ui-loop` needs `council`.

## Install

As a Claude Code plugin (skills are namespaced, e.g. `/emma:council`):

```sh
claude plugin marketplace add emmapowers/skills
claude plugin install emma@emmapowers
```

As a Codex plugin:

```sh
codex plugin marketplace add emmapowers/skills
codex plugin add emma@emmapowers
```

Or as plain skills for any agent supported by [`skills`](https://github.com/vercel-labs/skills):

```sh
npx skills add emmapowers/skills
```

Use one of these per agent: the plugin and the plain skills install the same skills twice.

## Credits

`council` is a fork of the [`council` skill in t3dotgg/tstack](https://github.com/t3dotgg/tstack/tree/main/skills/council) by Theo Browne, under the MIT License ([`skills/council/LICENSE`](skills/council/LICENSE)). This copy names a fixed set of members.

## License

MIT, see [LICENSE](LICENSE).

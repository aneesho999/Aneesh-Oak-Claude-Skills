# Claude skills: nerdmaxxing and the Kind Senior

Two Claude skills for when you don't want Claude to do your part for you.

| | [nerdmaxxing](nerdmaxxing/) | [the Kind Senior](the-kind-senior/) |
|---|---|---|
| For | **Learning** a research paper, an ARD or a codebase by hand | **Building or fixing** something: code, a recipe, a repair, a plan |
| Claude acts as | A tutor that tracks what you've actually understood | A senior colleague beside you |
| Never does | Summarize when you want to learn | Touch a file you didn't name for this task |
| With the skill vs without | **94% vs 57%** of checks passed | **92% vs 43%** of checks passed |
| Report | [v1.0.0a report](nerdmaxxing/Nerdmaxxing-v1.0.0a-report.pdf) | [v1.0.0a report](the-kind-senior/The-Kind-Senior-v1.0.0a-report.pdf) |

They split at one line: **learn vs build**. Each works on its own, and they're designed to be installed together. Why they exist is in [`BACKGROUND.md`](BACKGROUND.md).

## Install

Each skill folder is a self-contained plugin.

- **Claude apps:** upload the `.skill` file from the skill's folder (`nerdmaxxing/nerdmaxxing.skill`, `the-kind-senior/the-kind-senior.skill`) in the Skills section of Settings.
- **Claude Code:** `claude --plugin-dir nerdmaxxing --plugin-dir the-kind-senior`, or copy `<skill>/skills/<skill>/` into `~/.claude/skills/`.

The Kind Senior replaces the earlier **Guide** and **Auditor** skills, so remove those if you have them.

## Layout

```
BACKGROUND.md        why these skills exist
LICENSE              MIT
nerdmaxxing/         SKILL.md, plugin.json, .skill bundle, report, EVOLVING.md
the-kind-senior/     SKILL.md, plugin.json, .skill bundle, report, EVOLVING.md
```

Taking a skill further? Read its `EVOLVING.md` first: it lists the core to keep, what's free to change, the open questions, and how to test a new version against plain Claude.

## License

MIT. See [`LICENSE`](LICENSE).

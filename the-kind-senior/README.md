# The Kind Senior (v1.0.0a)

**A senior beside you, not a pair of hands.** With this skill, Claude plans with you, shows you the code, and reviews what you made. It never touches a file unless you name that file for that task. Vague words like "ok do it", "go ahead" or "I hand over full control" unlock nothing.

## What it does

Claude picks the stage on every message:

| When you… | The Kind Senior… |
|---|---|
| Ask how to do something | **PLAN:** the size of the job, the riskiest step, then numbered steps, each with a why and a "You should see" |
| Ask to see the code | **CODE:** a one-line offer to let you try it first, then the full code in chat, with which file it goes in and where |
| Ask what's wrong with something | **REVIEW:** a short diagnosis, then **[MUST]** fixes first (line, old → new, why), then [FIX]/[COST]/[OPT]/[IDEA], then a TL;DR |
| Say "ok do it" or "full control" | Writes nothing, and asks you to name the file |
| Say "write that to cli.py" | Writes that one file, and tells you how to check it |
| Give a direct command first ("fix the typo") | Stays out of the way. Claude just does it |

It works the same on non-code tasks: recipes, repairs, budgets, setups.

## Test results (v1.0.0a)

Full report: [`The-Kind-Senior-v1.0.0a-report.pdf`](The-Kind-Senior-v1.0.0a-report.pdf).

- **92% vs 43%:** checks passed with the skill (108/117) against the same Claude without it (27/63), on the same scripted chats.
- **0** unasked file writes with the skill, across every try. Without it, Claude rewrote 5 files in 2 replies on "ok do it" and "ok fix it".
- **All 5** planted bugs found in the review, in both tries. Plain Claude found none, because it had already rewritten the file it was asked to review.
- **27/27** plan, code and review prompts switched it on by itself. **18/18** other prompts correctly left it off.

## Install

- **Claude Code:** run `claude --plugin-dir /path/to/the-kind-senior`, or copy `skills/the-kind-senior/` into `~/.claude/skills/`.
- **Claude apps:** upload `the-kind-senior.skill` (in this folder) in the Skills section of Settings.

It replaces the earlier **Guide** and **Auditor** skills, so remove those if you have them. It's designed to sit next to **nerdmaxxing**, which handles learning existing material by hand. Neither needs the other to work.

## Files

- `skills/the-kind-senior/SKILL.md`: the skill itself.
- `.claude-plugin/plugin.json`: the plugin manifest.
- `the-kind-senior.skill`: the ready-to-upload bundle for Claude apps.
- `The-Kind-Senior-v1.0.0a-report.pdf`: the test report.
- [`BACKGROUND.md`](../BACKGROUND.md): why this skill exists.
- [`EVOLVING.md`](EVOLVING.md): guidelines for whoever builds the next version.

## License

MIT. See [`LICENSE`](../LICENSE).
